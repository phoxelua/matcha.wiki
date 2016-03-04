## Database

    class Database:
        """
        This singleton class manages the connection to Operator's database.
        """

        core = Lazy(lambda: Database())
        """Lazy instantiated reference to the database object."""

        full = Lazy(lambda: Database.instance_with_enum_populated())
        """
        :cvar full: Lazy instantiated reference to the database object with mappers configured.
        :type: Database
        """

        @classmethod
        def initialize_full(cls):
            cls.full

        @classmethod
        def initialize_core(cls):
            cls.core

        @classmethod
        def instance_with_enum_populated(cls):
            """
            Static initializer for instantiating a new Database and configuring mappers.
            :return: the Database object.
            """
            db = cls.core

            # noinspection PyUnresolvedReferences
            from operator_server.lib.database.enums import EnumerationEntityPopulator  # noqa
            configure_mappers()

            # Listen to sqlalchemy's events to trigger our own models commit events
            DatabaseMapperSignalEvents.register()
            DatabaseSessionSignalEvents.register()

            return db

        def __init__(self):
            """
            Initializes a new Database.
            :return: the Database object.
            """
            import operator_server.lib.modelsv2  # noqa
            from operator_server.lib.database.cache import caching_regions

            if opsetting['env'] != OP_SERVER_ENV_TESTING:
                self.engine = create_engine(
                    opsetting['mysqlv2'],
                    convert_unicode=True,
                    pool_recycle=3600,
                    isolation_level='READ_COMMITTED',
                )
                """The database connection."""

                PoolConfigurer.instance.configure_pool(self.engine.pool)

                self.session_factory = sessionmaker(
                    query_cls=query_callable(caching_regions),
                    autocommit=False,
                    autoflush=False,
                    bind=self.engine,
                    class_=UnsafeCommitSessionWithCommitEvents,
                    expire_on_commit=False
                )
                """A factory for obtaining a Session object."""

            else:
                self.engine = sqlalchemy.create_engine(
                    "sqlite://",
                    convert_unicode=False,
                    pool_recycle=3600,
                )
                self.session_factory = sessionmaker(
                    autocommit=False,
                    autoflush=False,
                    bind=self.engine,
                    class_=UnsafeCommitSessionWithCommitEvents,
                    expire_on_commit=False
                )
                self.drop_and_create_tables()

        @restrict_to_envs([OP_SERVER_ENV_TESTING])
        def drop_and_create_tables(self):
            """
            Truncates all the tables that were used for local testing.
            """

            # Drop all non-enum tables
            from operator_server.lib.modelsv2 import DeclarativeBaseModel

            with self.connection_with_fk_checks_disabled():

                DeclarativeBaseModel.metadata.drop_all(
                    bind=self.engine,
                    tables=DeclarativeBaseModel.metadata.tables.values()
                )

                # Create all tables
                for table in DeclarativeBaseModel.metadata.tables.values():
                    for column in table.columns:
                        if type(column.type) in [sqlalchemy.BigInteger, sqlalchemy.BIGINT]:
                            column.type = sqlalchemy.Integer()
                        elif type(column.type) == sqlalchemy.DECIMAL:
                            column.type = sqlalchemy.FLOAT()
                        elif type(column.type) in [sqlalchemy.TEXT, sqlalchemy.Text]:
                            # Remove collation, if any
                            column.type = sqlalchemy.TEXT()
                        elif type(column.type) in [sqlalchemy.VARCHAR, sqlalchemy.String]:
                            # Remove collation, if any
                            column.type = sqlalchemy.VARCHAR()
                        elif type(column.type) == sqlalchemy.BigInteger:
                            column.type = sqlalchemy.INTEGER()

                DeclarativeBaseModel.metadata.create_all(bind=self.engine)

        @staticmethod
        def is_db_disconnected(error):
            if not hasattr(error, 'orig'):
                return False
            error_code = error.orig[0]
            return error_code in [2006, 2013]

        @contextmanager
        def connection_with_fk_checks_disabled(self):
            """
            Provides context management for a DB connection with foreign key checks off.
            :return: a context managed DB connection.
            """
            connection = self.engine.connect()
            try:
                connection.execute("PRAGMA foreign_keys=OFF;")
                yield connection
                connection.execute("PRAGMA foreign_keys=ON;")
            finally:
                connection.close()

        @staticmethod
        @contextmanager
        def get_database_safe_session(sess_factory):
            """
            Provides context management for a session created from the specified `session_factory`.
            :type sess_factory: sqlalchemy.orm.sessionmaker
            :param sess_factory: the session factory
            :rtype: sqlalchemy.orm.Session
            :return: a context managed session
            """
            safe_session = sess_factory()
            try:
                yield safe_session
            except:
                safe_session.rollback()
                raise
            finally:
                safe_session.close()

## DeclarativeBaseModel

    DeclarativeBaseModel = declarative_base(cls=DatabaseModelBase, metadata=metadata, metaclass=DeclarativeABCMeta)

## PrimaryKeyIdBase

    class PrimaryKeyIdBase(DeclarativeBaseModel):
        __abstract__ = True

        id = Column(BigInteger, primary_key=True, autoincrement=True)

        def __eq__(self, other):
            return type(self) == type(other) and self.id == other.id

        def __hash__(self):
            return hash(str(type(self)) + str(self.id))

        @classmethod
        def by_id(cls, session, object_id, expand_str=None):
            if expand_str:
                from operator_server.lib.odata import query
                if (cls, (object_id,)) in session.identity_map:
                    instance_in_session = session.query(cls).get(object_id)
                    session.expunge(instance_in_session)

                option_mapper = query.QueryOptionMapper(session.query(cls))
                option_mapper.apply_options_from_dict({query.ExpandOption.KEY: expand_str})
                obj = option_mapper.get_query().get(object_id)
                return obj
            else:
                return session.query(
                    cls
                ).options(
                    lazyload('*')
                ).filter(
                    cls.id == object_id
                ).one()

        @classmethod
        def all(cls, session):
            return session.query(cls).all()

        @classmethod
        def by_ids(cls, session, ids):
            objs = session.query(cls).filter(cls.id.in_(ids)).all()
            return {obj.id: obj for obj in objs}

        @classmethod
        def _repr_attributes(cls):
            return super()._repr_attributes() | OrderedSet([cls.id])

## TimestampBase

    class TimestampBase(PrimaryKeyIdBase):
        __abstract__ = True

        time_created = Column(
            UTCDateTime(timezone=True),
            nullable=False,
            default=lambda: utc_datetime_now()
        )
        time_updated = Column(
            UTCDateTime(timezone=True),
            nullable=False,
            default=lambda: utc_datetime_now(),
            onupdate=lambda: utc_datetime_now()
        )
        is_deleted = Column(Boolean, nullable=False, default=False, index=True)
