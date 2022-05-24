Type: BaseBlocks_Property


	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_Terrain_BaseBlockLookup_PropertyBag/BaseBlocks_Property
	System.String get_Name()
		return "BaseBlocks"



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_Terrain_BaseBlockLookup_PropertyBag/BaseBlocks_Property
	System.Boolean get_IsReadOnly()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_Terrain_BaseBlockLookup_PropertyBag/BaseBlocks_Property
	System.Void .ctor()

		base..ctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BaseBlockLookup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.FieldInfo field = typeFromHandle.GetField("BaseBlocks", 20) //(String name, BindingFlags bindingAttr)

		System.Collections.Generic.IEnumerable`1<System.Attribute> customAttributes = System.Reflection.CustomAttributeExtensions.GetCustomAttributes(field) //(MemberInfo element)

		base.AddAttributes(customAttributes) //(IEnumerable`1 attributes)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_Terrain_BaseBlockLookup_PropertyBag/BaseBlocks_Property
	Unity.Collections.NativeHashMap`2<System.UInt32,Unity.Entities.Entity> GetValue(ProjectM.Terrain.BaseBlockLookup& container)
		this.m_Attributes = constant1
		return this



	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.ProjectM_Terrain_BaseBlockLookup_PropertyBag/BaseBlocks_Property
	System.Void SetValue(ProjectM.Terrain.BaseBlockLookup& container, Unity.Collections.NativeHashMap`2<System.UInt32,Unity.Entities.Entity> value)
		container.BaseBlocks = constant1
		return


