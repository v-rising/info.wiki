Type: NameNotUsed_Property


	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/NameNotUsed_Property
	System.String get_Name()
		return "NameNotUsed"



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/NameNotUsed_Property
	System.Boolean get_IsReadOnly()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/NameNotUsed_Property
	System.Void .ctor()

		base..ctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MapIconStates' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.FieldInfo field = typeFromHandle.GetField("NameNotUsed", 20) //(String name, BindingFlags bindingAttr)

		System.Collections.Generic.IEnumerable`1<System.Attribute> customAttributes = System.Reflection.CustomAttributeExtensions.GetCustomAttributes(field) //(MemberInfo element)

		base.AddAttributes(customAttributes) //(IEnumerable`1 attributes)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/NameNotUsed_Property
	System.String GetValue(ProjectM.MapIconStates& container)
		return constant1



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/NameNotUsed_Property
	System.Void SetValue(ProjectM.MapIconStates& container, System.String value)
		container.NameNotUsed = value


