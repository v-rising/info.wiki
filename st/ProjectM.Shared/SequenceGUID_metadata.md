Type: ProjectM.SequenceGUID:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		System.IEquatable`1<ProjectM.SequenceGUID>

	Field: GuidHash
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0077ED40
		Ram Offset 0x18077f940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guidHash
			Type: System.Int32
			Default Value: 
	Method: IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015365E0
		Ram Offset 0x1815371e0
		Virtual Method Slot: 65535

	Method: get_Empty:
		Accessibility: Public
		Return Type: ProjectM.SequenceGUID
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 65535

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01536550
		Ram Offset 0x181537150
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.SequenceGUID
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01536600
		Ram Offset 0x181537200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid1
			Type: ProjectM.SequenceGUID
			Default Value: 
		Parameter 1:
			Name: guid2
			Type: ProjectM.SequenceGUID
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015365F0
		Ram Offset 0x1815371f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid1
			Type: ProjectM.SequenceGUID
			Default Value: 
		Parameter 1:
			Name: guid2
			Type: ProjectM.SequenceGUID
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01536560
		Ram Offset 0x181537160
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x008B9610
		Ram Offset 0x1808ba210
		Virtual Method Slot: 2

	Method: ToPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00704770
		Ram Offset 0x180705370
		Virtual Method Slot: 65535
