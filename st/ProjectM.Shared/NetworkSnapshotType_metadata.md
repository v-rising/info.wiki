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
		File Offset 0x00FBFF80
		Ram Offset 0x180fc0b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FEAF70
		Ram Offset 0x180febb70
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00704660
		Ram Offset 0x180705260
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D30240
		Ram Offset 0x181d30e40
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FEAF80
		Ram Offset 0x180febb80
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
		File Offset 0x00FEAFA0
		Ram Offset 0x180febba0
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
		File Offset 0x00FEAF90
		Ram Offset 0x180febb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt16
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: System.UInt16
		File Offset 0x00FEAF90
		Ram Offset 0x180febb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: snapshot
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01D302D0
		Ram Offset 0x181d30ed0
		Virtual Method Slot: 3
