Type: Normal_Property


	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/Normal_Property
	System.String get_Name()
		return "Normal"



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/Normal_Property
	System.Boolean get_IsReadOnly()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/Normal_Property
	System.Void .ctor()

		base..ctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MapIconStates' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.FieldInfo field = typeFromHandle.GetField("Normal", 20) //(String name, BindingFlags bindingAttr)

		System.Collections.Generic.IEnumerable`1<System.Attribute> customAttributes = System.Reflection.CustomAttributeExtensions.GetCustomAttributes(field) //(MemberInfo element)

		base.AddAttributes(customAttributes) //(IEnumerable`1 attributes)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/Normal_Property
	ProjectM.MapIconOverrideState GetValue(ProjectM.MapIconStates& container)
		this.m_Attributes = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/Normal_Property
	System.Void SetValue(ProjectM.MapIconStates& container, ProjectM.MapIconOverrideState value)
		  = value.
		container.Normal = constant1
		  = value.
		container. = 
		  = value.
		container. = constant1
		UnityEngine.Color color = value.Header.Color
		container. = 
		System.Boolean overrideTransitionTime = value.Header.OverrideTransitionTime
		container.Normal.Header.Color = color
		UnityEngine.Color color2 = value.SubHeader.Color
		container.Normal.Header.OverrideTransitionTime = overrideTransitionTime
		container.Normal.SubHeader.Color = color2


