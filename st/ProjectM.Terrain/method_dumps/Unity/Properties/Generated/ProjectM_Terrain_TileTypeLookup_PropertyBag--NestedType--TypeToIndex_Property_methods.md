Type: TypeToIndex_Property


	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_Terrain_TileTypeLookup_PropertyBag/TypeToIndex_Property
	System.String get_Name()
		return "TypeToIndex"



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_Terrain_TileTypeLookup_PropertyBag/TypeToIndex_Property
	System.Boolean get_IsReadOnly()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_Terrain_TileTypeLookup_PropertyBag/TypeToIndex_Property
	System.Void .ctor()

		base..ctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'TileTypeLookup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.FieldInfo field = typeFromHandle.GetField("TypeToIndex", 20) //(String name, BindingFlags bindingAttr)

		System.Collections.Generic.IEnumerable`1<System.Attribute> customAttributes = System.Reflection.CustomAttributeExtensions.GetCustomAttributes(field) //(MemberInfo element)

		base.AddAttributes(customAttributes) //(IEnumerable`1 attributes)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_Terrain_TileTypeLookup_PropertyBag/TypeToIndex_Property
	Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> GetValue(ProjectM.Terrain.TileTypeLookup& container)
		this.m_Attributes = 
		return this



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_Terrain_TileTypeLookup_PropertyBag/TypeToIndex_Property
	System.Void SetValue(ProjectM.Terrain.TileTypeLookup& container, Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,System.UInt16> value)
		container.TypeToIndex = constant1
		return


