Type: SerializedHash


	Generated Pseudocode:

	Declaring Type: Unity.Properties.Generated.Unity_Entities_BlobAssetReferenceData_PropertyBag/SerializedHash
	System.Void .ctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BlobAssetReferenceData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int32 36 = 36

		System.Reflection.PropertyInfo property = typeFromHandle.GetProperty("SerializedHash", 36) //(String name, BindingFlags bindingAttr)

		base..ctor(property, "SerializedHash") //(PropertyInfo info, String name)
		return
		throw new System.NullReferenceException()


