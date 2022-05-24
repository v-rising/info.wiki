Type: ShowIfAttribute


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowIfAttribute
	System.String get_comparedPropertyName()
		System.String comparedPropertyName = this.<comparedPropertyName>k__BackingField
		return comparedPropertyName



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowIfAttribute
	System.Void set_comparedPropertyName(System.String value)
		this.<comparedPropertyName>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowIfAttribute
	System.Object get_comparedValue()
		System.Object comparedValue = this.<comparedValue>k__BackingField
		return comparedValue



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowIfAttribute
	System.Void set_comparedValue(System.Object value)
		this.<comparedValue>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowIfAttribute
	ProjectM.ComparisonType get_comparisonType()
		ProjectM.ComparisonType comparisonType = this.<comparisonType>k__BackingField
		return comparisonType



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowIfAttribute
	System.Void set_comparisonType(ProjectM.ComparisonType value)
		this.<comparisonType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowIfAttribute
	ProjectM.FieldDisableType get_disablingType()
		ProjectM.FieldDisableType disablingType = this.<disablingType>k__BackingField
		return disablingType



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowIfAttribute
	System.Void set_disablingType(ProjectM.FieldDisableType value)
		this.<disablingType>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowIfAttribute
	System.Void .ctor(System.String comparedPropertyName, System.Object comparedValue, ProjectM.ComparisonType comparisonType, ProjectM.FieldDisableType disablingType)
		System.Int32 local5 = comparisonType.value__

		base..ctor()
		this.<comparedPropertyName>k__BackingField = comparedPropertyName
		this.<comparedValue>k__BackingField = comparedValue
		this.<comparisonType>k__BackingField = local5
		this.<disablingType>k__BackingField = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowIfAttribute
	System.Void .ctor(System.String comparedPropertyName, System.Boolean comparedValue, ProjectM.ComparisonType comparisonType, ProjectM.FieldDisableType disablingType)
		System.Int32 local5 = comparisonType.value__

		base..ctor()
		this.<comparedPropertyName>k__BackingField = comparedPropertyName
		this.<comparedValue>k__BackingField = Boolean
		this.<comparisonType>k__BackingField = local5
		this.<disablingType>k__BackingField = 0
		return


