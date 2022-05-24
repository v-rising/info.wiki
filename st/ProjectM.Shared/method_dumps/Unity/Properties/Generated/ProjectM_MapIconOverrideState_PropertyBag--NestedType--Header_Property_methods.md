Type: Header_Property


	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconOverrideState_PropertyBag/Header_Property
	System.String get_Name()
		return "Header"



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconOverrideState_PropertyBag/Header_Property
	System.Boolean get_IsReadOnly()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconOverrideState_PropertyBag/Header_Property
	System.Void .ctor()

		base..ctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MapIconOverrideState' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.FieldInfo field = typeFromHandle.GetField("Header", 20) //(String name, BindingFlags bindingAttr)

		System.Collections.Generic.IEnumerable`1<System.Attribute> customAttributes = System.Reflection.CustomAttributeExtensions.GetCustomAttributes(field) //(MemberInfo element)

		base.AddAttributes(customAttributes) //(IEnumerable`1 attributes)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconOverrideState_PropertyBag/Header_Property
	ProjectM.MapIconLabelOverrideSettings GetValue(ProjectM.MapIconOverrideState& container)
		this.m_Attributes = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconOverrideState_PropertyBag/Header_Property
	System.Void SetValue(ProjectM.MapIconOverrideState& container, ProjectM.MapIconLabelOverrideSettings value)
		System.Single single = value.Color.b
		container.Header = constant1
		container.Header.Color.b = single
		return


