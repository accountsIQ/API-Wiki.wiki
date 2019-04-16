````
BudgetEntry
{
  string GlAccountCode;
  string GlAccountName;
  string Department;
  string DepartmentID;
  string IsDepartmentActive,
  List<PeriodData> Data;
  List<DataErrorDTO> ValidationErrors;

  bool HasErrors;
}
````

[[PeriodData]]

[[DataErrorDTO]]