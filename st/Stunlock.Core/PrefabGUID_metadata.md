Type: ProjectM.PrefabGUID:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		System.IEquatable`1<ProjectM.PrefabGUID>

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

	Method: HasValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04561290
		Ram Offset 0x184561e90
		Virtual Method Slot: 65535

	Method: get_Empty:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 65535

	Method: FromGuidString:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x04561250
		Ram Offset 0x184561e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: assetGuid
			Type: System.String
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01536550
		Ram Offset 0x181537150
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01536600
		Ram Offset 0x181537200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid1
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: guid2
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015365F0
		Ram Offset 0x1815371f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: guid1
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: guid2
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x045611D0
		Ram Offset 0x184561dd0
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

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x045612A0
		Ram Offset 0x184561ea0
		Virtual Method Slot: 3
