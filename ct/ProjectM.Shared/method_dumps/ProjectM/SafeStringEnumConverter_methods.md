Type: SafeStringEnumConverter


	Generated Pseudocode:

	Declaring Type: ProjectM.SafeStringEnumConverter
	System.Object get_DefaultValue()
		System.Object DefaultValue = this.<DefaultValue>k__BackingField
		return DefaultValue



	Generated Pseudocode:

	Declaring Type: ProjectM.SafeStringEnumConverter
	System.Void .ctor(System.Object defaultValue)

		base..ctor()
		this.<DefaultValue>k__BackingField = defaultValue



	Generated Pseudocode:

	Declaring Type: ProjectM.SafeStringEnumConverter
	System.Object ReadJson(Newtonsoft.Json.JsonReader reader, System.Type objectType, System.Object existingValue, Newtonsoft.Json.JsonSerializer serializer)

		System.Object object = base.ReadJson()
		return constant2


