Type: Sprite_Property


	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconIconOverrideSettings_PropertyBag/Sprite_Property
	System.String get_Name()
		return "Sprite"



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconIconOverrideSettings_PropertyBag/Sprite_Property
	System.Boolean get_IsReadOnly()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconIconOverrideSettings_PropertyBag/Sprite_Property
	System.Void .ctor()

		base..ctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MapIconIconOverrideSettings' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.FieldInfo field = typeFromHandle.GetField("Sprite", 20) //(String name, BindingFlags bindingAttr)

		System.Collections.Generic.IEnumerable`1<System.Attribute> customAttributes = System.Reflection.CustomAttributeExtensions.GetCustomAttributes(field) //(MemberInfo element)

		base.AddAttributes(customAttributes) //(IEnumerable`1 attributes)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconIconOverrideSettings_PropertyBag/Sprite_Property
	UnityEngine.Sprite GetValue(ProjectM.MapIconIconOverrideSettings& container)
		UnityEngine.Sprite sprite = container.Sprite
		return sprite



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_MapIconIconOverrideSettings_PropertyBag/Sprite_Property
	System.Void SetValue(ProjectM.MapIconIconOverrideSettings& container, UnityEngine.Sprite value)
		container.Sprite = value


