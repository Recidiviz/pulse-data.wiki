# What is the Data Converter?
The [data converter](https://github.com/Recidiviz/recidiviz-data/tree/master/recidiviz/persistence/converter) is responsible for converting the parsed [IngestInfo proto](https://github.com/Recidiviz/recidiviz-data/blob/master/recidiviz/ingest/models/ingest_info.proto) to a standardized [python object](https://github.com/Recidiviz/recidiviz-data/blob/master/recidiviz/persistence/entities.py). This process involves steps like: string normalization, date parsing, inferring unset fields and Enum parsing.

# A note on enums
Some fields on the IngestInfo proto are parsed into Enums. For example, a string parsed as a ChargeDegree must be mappable to one of: FIRST, SECOND, THIRD, FOURTH or EXTERNAL_UNKNOWN.
EXTERNAL_UNKNOWN is a special value that exists for some enums in the schema. This value should only be used if the data source explicitly lists a value as ‘unknown’; if a value is not present it should not have any enum value.

Because all strings for an enum field must map to an enum value, each enum defines mappings from strings to enum values. For example, the string `’1’` and the string `’FIRST’` both map to the enum `ChargeDegree.FIRST`. These mappings are defined in each enum’s class and are accessed by the converter using the enum’s `parse()` method.

For example:
```ChargeDegree.parse(‘1’) == ChargeDegree.FIRST```

Individual scrapers can extend this default behavior by defining additional enum overrides.

# How to use Enum Overrides

Enum Overrides can be set on each individual scraper by overriding the `get_enum_overrides()` method. This method returns an EnumOverrides object that contains additional mappings based on exact string matches and predicates. The object can also specify strings that should be ignored.

```
# Map all parsed gender strings ‘U’ to Gender.EXTERNAL_UNKNOWN
overrides_builder.add('U', Gender.EXTERNAL_UNKNOWN)

# Ignore all parsed gender strings that start with the string ‘NONE’
overrides_builder.ignore(lambda s: s.startswith(‘NONE’), Gender)
```

Additionally, EnumOverrides can define mappings across enum fields within the same entity object. For example, a website may list values that we parse as Race under the ‘Gender’ field. The overrides object could then define a custom mapping:
```
# Map all parsed gender strings ‘B’ to Race.BLACK
overrides_builder.add('B', Race.BLACK, Gender)
```


Because the BaseScraper includes a set of default enum overrides (e.g. to correctly map ethnicities that are parsed as a race), additional enum overrides should be built upon the EnumOverrides returned from calling `super(MyNewScraper, self).get_enum_overrides().to_builder()`
