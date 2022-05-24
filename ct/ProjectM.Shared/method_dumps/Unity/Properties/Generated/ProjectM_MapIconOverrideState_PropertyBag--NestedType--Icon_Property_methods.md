Type: Icon_Property


	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconOverrideState_PropertyBag/Icon_Property
	System.String get_Name()
		return "Icon"



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconOverrideState_PropertyBag/Icon_Property
	System.Boolean get_IsReadOnly()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconOverrideState_PropertyBag/Icon_Property
	System.Void .ctor()

		base..ctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MapIconOverrideState' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.FieldInfo field = typeFromHandle.GetField("Icon", 20) //(String name, BindingFlags bindingAttr)

		System.Collections.Generic.IEnumerable`1<System.Attribute> customAttributes = System.Reflection.CustomAttributeExtensions.GetCustomAttributes(field) //(MemberInfo element)

		base.AddAttributes(customAttributes) //(IEnumerable`1 attributes)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconOverrideState_PropertyBag/Icon_Property
	ProjectM.MapIconIconOverrideSettings GetValue(ProjectM.MapIconOverrideState& container)
		this.m_Attributes = constant1
		this. = 
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconOverrideState_PropertyBag/Icon_Property
	System.Void SetValue(ProjectM.MapIconOverrideState& container, ProjectM.MapIconIconOverrideSettings value)
		System.Boolean overrideColor = value.OverrideColor
		container.Icon = constant1
		System.Single single = value.Color.a
		container. = overrideColor
		container. = single


