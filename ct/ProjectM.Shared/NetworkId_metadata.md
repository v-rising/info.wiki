Type: ProjectM.Network.NetworkId:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		System.IEquatable`1<ProjectM.Network.NetworkId>

	Static Field: Empty
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Index
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Generation
		Type: System.Byte
		Offset in Defining Type: 0x4
		Has Default: False

	Method: get_IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02D2BFE0
		Ram Offset 0x182d2d1e0
		Virtual Method Slot: 65535

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386AFF0
		Ram Offset 0x18386c1f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386B010
		Ram Offset 0x18386c210
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386B290
		Ram Offset 0x18386c490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value1
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: value2
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0386B270
		Ram Offset 0x18386c470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value1
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: value2
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0386B060
		Ram Offset 0x18386c260
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0386B1D0
		Ram Offset 0x18386c3d0
		Virtual Method Slot: 3

	Method: GetNetworkedEntity:
		Accessibility: Public
		Return Type: ProjectM.NetworkedEntity
		File Offset 0x0386B0D0
		Ram Offset 0x18386c2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkedEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535
