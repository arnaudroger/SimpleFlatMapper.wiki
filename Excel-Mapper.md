# Quick start

    File file = new File("file.xls");
    SheetMapper<DbObject> mapper = 
            SheetMapperFactory
                    .newInstance()
                    .newMapper(DbObject.class);

    try (InputStream is = new FileInputStream(file);
            Workbook workbook = new HSSFWorkbook(is)){
        mapper.stream(workbook.getSheetAt(0)).forEach(System.out::println);
    }


[Property Mapping](Property-Mapping)

[1 - n relationship works the same as JdbcMapper](SimpleFlatMapper-JdbcMapper-1-N-relationship)