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
		File Offset 0x013CB360
		Ram Offset 0x1813cbf60
		Virtual Method Slot: 65535

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D2FF30
		Ram Offset 0x181d30b30
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D2FF50
		Ram Offset 0x181d30b50
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D301D0
		Ram Offset 0x181d30dd0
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
		File Offset 0x01D301B0
		Ram Offset 0x181d30db0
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
		File Offset 0x01D2FFA0
		Ram Offset 0x181d30ba0
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01D30110
		Ram Offset 0x181d30d10
		Virtual Method Slot: 3

	Method: GetNetworkedEntity:
		Accessibility: Public
		Return Type: ProjectM.NetworkedEntity
		File Offset 0x01D30010
		Ram Offset 0x181d30c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkedEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535
