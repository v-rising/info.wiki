Type: MagicaCloth.PhysicsTeamData:
	Base Class: 
		System.Object

	Interfaces:
		MagicaCloth.IDataHash

	Field: colliderList
		Type: System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: penetrationIgnoreColliderList
		Type: System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: mergeAvatarCollider
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: addColliderList
		Type: System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7C260
		Ram Offset 0x181a7ce60
		Virtual Method Slot: 4

	Method: Init:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7C2A0
		Ram Offset 0x181a7cea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7BF90
		Ram Offset 0x181a7cb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: AddCollider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7BED0
		Ram Offset 0x181a7cad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collider
			Type: MagicaCloth.ColliderComponent
			Default Value: 
	Method: RemoveCollider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7C410
		Ram Offset 0x181a7d010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collider
			Type: MagicaCloth.ColliderComponent
			Default Value: 
	Method: get_ColliderCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7C5F0
		Ram Offset 0x181a7d1f0
		Virtual Method Slot: 65535

	Method: get_ColliderList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: get_PenetrationIgnoreColliderList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: get_MergeAvatarCollider:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DB6D80
		Ram Offset 0x180db7980
		Virtual Method Slot: 65535

	Method: ValidateColliderList:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7C4D0
		Ram Offset 0x181a7d0d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7C510
		Ram Offset 0x181a7d110
		Virtual Method Slot: 65535
