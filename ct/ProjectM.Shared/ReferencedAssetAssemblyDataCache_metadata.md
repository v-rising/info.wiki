Type: ProjectM.ReferencedAssetAssemblyDataCache:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData
		ProjectM.ReferencedAssetAssemblyDataCache/IReferencedAssetData
		ProjectM.ReferencedAssetAssemblyDataCache/<>c

	Static Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _TypesWithReferences
		Type: System.Collections.Generic.Dictionary`2<System.Type,ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _ComponentTypesWithReferences
		Type: System.Collections.Generic.Dictionary`2<System.Type,ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData>
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: _ObjectsWithReferences
		Type: System.Collections.Generic.Dictionary`2<System.Type,ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: TryGetReferenceData:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02BD86B0
		Ram Offset 0x182bd98b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: coreTypeDefinition
			Type: ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData
			Default Value: 
	Method: VerifyInitialized:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BD8840
		Ram Offset 0x182bd9a40
		Virtual Method Slot: 65535

	Method: ExpandDerivedTypes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BD8340
		Ram Offset 0x182bd9540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: requiredPrefabLinks
			Type: System.Collections.Generic.Dictionary`2<System.Type, ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData>
			Default Value: 
	Method: GetTypesDerivedFrom:
		Accessibility: Private
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x02BD8650
		Ram Offset 0x182bd9850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: GetFieldsWithAttribute:
		Accessibility: Private
		Return Type: System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo>
		File Offset 0x03FBF430
		Ram Offset 0x183fc0630
		Virtual Method Slot: 65535

	Method: BuildAndValidateReference:
		Accessibility: Private
		Return Type: ProjectM.ReferencedAssetAssemblyDataCache/IReferencedAssetData
		File Offset 0x02BD7DA0
		Ram Offset 0x182bd8fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reference
			Type: ProjectM.ReferencedAssetAssemblyDataCache/IReferencedAssetData
			Default Value: 
	Method: <ExpandDerivedTypes>g__GetOrAddReferences|6_0:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02BD8730
		Ram Offset 0x182bd9930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: originalTypeData
			Type: ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData
			Default Value: 
		Parameter 2:
			Name: target
			Type: System.Collections.Generic.Dictionary`2<System.Type, ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData>
			Default Value: 