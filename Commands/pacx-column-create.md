# pacx column create

Creates a new column on a given Dataverse table

## Arguments

| Long Name           | Short Name | Required? | Description                                                                                                                  | Default value | Valid values                                                                                                                                                                             |
|---------------------|------------|-----------|------------------------------------------------------------------------------------------------------------------------------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| table               | t          | Yes       | The name of the entity for which you want to create an attribute                                                             | -             | String                                                                                                                                                                                   |
| solution            | s          |           | The name of the unmanaged solution to which you want to add this attribute.                                                  | -             | String                                                                                                                                                                                   |
| name                | n          | Yes       | The display name of the attribute.                                                                                           | -             | String                                                                                                                                                                                   |
| schemaName          | sn         |           | The schema name of the attribute.
If not specified, is deducted from the display name                                        | -             | String                                                                                                                                                                                   |
| description         | d          |           | The description of the attribute.                                                                                            | -             | String                                                                                                                                                                                   |
| type                | at         |           | The type of the attribute. Default: string                                                                                   | -             | Boolean
Customer
DateTime
Decimal
Double
Integer
Lookup
Memo
Money
Owner
PartyList
Picklist
State
Status
String
Uniqueidentifier
CalendarRules
Virtual
BigInt
ManagedProperty
EntityName |
| stringFormat        | f          |           | The format of the string attribute (default: Text).                                                                          | -             | Email
Text
TextArea
Url
TickerSymbol
PhoneticGuide
VersionNumber
Phone
Json
RichText                                                                                                     |
| requiredLevel       | r          |           | The required level of the attribute.                                                                                         | -             | None
SystemRequired
ApplicationRequired
Recommended                                                                                                                                      |
| len                 | l          |           | The maximum length for string attribute.                                                                                     | -             | Nullable`1                                                                                                                                                                               |
| autoNumber          | an         |           | In case of autonumber field, the autonumber format to apply.                                                                 | -             | String                                                                                                                                                                                   |
| audit               | a          |           | Indicates whether the attribute is enabled for auditing (default: true).                                                     | -             | true, false                                                                                                                                                                              |
| options             | o          |           | The list of options for the attribute, as a single string separated by comma or pipe.
Values will be automatically generated | -             | String                                                                                                                                                                                   |
| globalOptionSetName | gon        |           | For Picklist type columns that must be tied to a global option set,
provides the name of the global option set.              | -             | String                                                                                                                                                                                   |
| multiselect         | m          |           | Indicates whether the attribute is a multi-select picklist (default: false).                                                 | False         | true, false                                                                                                                                                                              |
