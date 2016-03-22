        public static void MapToObject(IDataReader reader, object obj)
        {
            var type = obj.GetType();
            var schemaTable = reader.GetSchemaTable();
            

            foreach (DataRow row in schemaTable.Rows)
            {
                var name = row[0] as string;
                var property = type.GetProperty(name);
                var value = reader[name];
                if (null != property && value.GetType() != typeof(DBNull))
                {
                    property.SetValue(obj, reader[name], null);
                }
            }
        }