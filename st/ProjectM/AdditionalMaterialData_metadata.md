Type: ProjectM.Sequencer.AdditionalMaterialData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: AdditionalMaterials
		Type: Unity.Collections.NativeList`1<ProjectM.Sequencer.AdditionalMaterialOutput>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Entities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049529D0
		Ram Offset 0x1849535d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049527D0
		Ram Offset 0x1849533d0
		Virtual Method Slot: 65535

	Method: CopyFrom:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04952830
		Ram Offset 0x184953430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: ProjectM.Sequencer.AdditionalMaterialData
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04952970
		Ram Offset 0x184953570
		Virtual Method Slot: 65535
