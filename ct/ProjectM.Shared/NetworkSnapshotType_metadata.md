Type: ProjectM.Network.NetworkSnapshotType:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.ISharedComponentData
		System.IEquatable`1<ProjectM.Network.NetworkSnapshotType>

	Static Field: None
		Type: System.UInt16
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Field: Value
		Type: System.UInt16
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027BC790
		Ram Offset 0x1827bd990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00CFF4D0
		Ram Offset 0x180d006d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D00F50
		Ram Offset 0x180d02150
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386B300
		Ram Offset 0x18386c500
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E7710
		Ram Offset 0x1827e8910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E7720
		Ram Offset 0x1827e8920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
		Parameter 1:
			Name: b
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.Network.NetworkSnapshotType
		File Offset 0x00D198D0
		Ram Offset 0x180d1aad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x00D198D0
		Ram Offset 0x180d1aad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshot
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0386B390
		Ram Offset 0x18386c590
		Virtual Method Slot: 3
