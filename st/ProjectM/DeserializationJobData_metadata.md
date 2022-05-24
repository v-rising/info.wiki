Type: ProjectM.DeserializationJobData:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Nested Types:
		ProjectM.DeserializationJobData/HeaderData
		ProjectM.DeserializationJobData/OldPrefabData
		ProjectM.DeserializationJobData/DeserializedArchetype

	Field: OldToNewEntities
		Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Header
		Type: ProjectM.DeserializationJobData/HeaderData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Archetypes
		Type: System.Collections.Generic.List`1<ProjectM.DeserializationJobData/DeserializedArchetype>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: EntityToArchetype
		Type: System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,ProjectM.DeserializationJobData/DeserializedArchetype>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: OldTypeIndexToNewTypeIndex
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C76A0
		Ram Offset 0x1849c82a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: header
			Type: ProjectM.DeserializationJobData/HeaderData
			Default Value: 
		Parameter 1:
			Name: oldTypeIndexToNewTypeIndex
			Type: System.Collections.Generic.Dictionary`2<System.Int32, System.Int32>
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049C7540
		Ram Offset 0x1849c8140
		Virtual Method Slot: 4
