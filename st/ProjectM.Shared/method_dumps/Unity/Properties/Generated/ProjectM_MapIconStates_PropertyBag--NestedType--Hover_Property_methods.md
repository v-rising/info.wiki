Type: Hover_Property


	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/Hover_Property
	System.String get_Name()
		return "Hover"



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/Hover_Property
	System.Boolean get_IsReadOnly()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/Hover_Property
	System.Void .ctor()

		base..ctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MapIconStates' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.FieldInfo field = typeFromHandle.GetField("Hover", 20) //(String name, BindingFlags bindingAttr)

		System.Collections.Generic.IEnumerable`1<System.Attribute> customAttributes = System.Reflection.CustomAttributeExtensions.GetCustomAttributes(field) //(MemberInfo element)

		base.AddAttributes(customAttributes) //(IEnumerable`1 attributes)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/Hover_Property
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

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconStates_PropertyBag/Hover_Property
	System.Void SetValue(ProjectM.MapIconStates& container, ProjectM.MapIconOverrideState value)
		  = value.
		container.Hover = constant1
		  = value.
		container. = 
		  = value.
		container. = constant1
		UnityEngine.Color color = value.Header.Color
		container. = 
		System.Boolean overrideTransitionTime = value.Header.OverrideTransitionTime
		container.Hover.Header.Color = color
		UnityEngine.Color color2 = value.SubHeader.Color
		container.Hover.Header.OverrideTransitionTime = overrideTransitionTime
		container.Hover.SubHeader.Color = color2


