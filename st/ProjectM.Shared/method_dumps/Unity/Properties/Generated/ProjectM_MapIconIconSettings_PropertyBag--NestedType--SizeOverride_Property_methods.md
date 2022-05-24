Type: SizeOverride_Property


	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconIconSettings_PropertyBag/SizeOverride_Property
	System.String get_Name()
		return "SizeOverride"



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconIconSettings_PropertyBag/SizeOverride_Property
	System.Boolean get_IsReadOnly()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconIconSettings_PropertyBag/SizeOverride_Property
	System.Void .ctor()

		base..ctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MapIconIconSettings' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.FieldInfo field = typeFromHandle.GetField("SizeOverride", 20) //(String name, BindingFlags bindingAttr)

		System.Collections.Generic.IEnumerable`1<System.Attribute> customAttributes = System.Reflection.CustomAttributeExtensions.GetCustomAttributes(field) //(MemberInfo element)

		base.AddAttributes(customAttributes) //(IEnumerable`1 attributes)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconIconSettings_PropertyBag/SizeOverride_Property
	UnityEngine.Vector2 GetValue(ProjectM.MapIconIconSettings& container)
		return 



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconIconSettings_PropertyBag/SizeOverride_Property
	System.Void SetValue(ProjectM.MapIconIconSettings& container, UnityEngine.Vector2 value)
		container.SizeOverride = value
		container.SizeOverride.y = 0
		return


