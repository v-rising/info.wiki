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
		File Offset 0x0360CBE0
		Ram Offset 0x18360dde0
		Virtual Method Slot: 4

	Method: Init:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360CC20
		Ram Offset 0x18360de20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360C910
		Ram Offset 0x18360db10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: AddCollider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360C850
		Ram Offset 0x18360da50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collider
			Type: MagicaCloth.ColliderComponent
			Default Value: 
	Method: RemoveCollider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360CD90
		Ram Offset 0x18360df90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collider
			Type: MagicaCloth.ColliderComponent
			Default Value: 
	Method: get_ColliderCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0360CF70
		Ram Offset 0x18360e170
		Virtual Method Slot: 65535

	Method: get_ColliderList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: get_PenetrationIgnoreColliderList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: get_MergeAvatarCollider:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C81A50
		Ram Offset 0x180c82c50
		Virtual Method Slot: 65535

	Method: ValidateColliderList:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360CE50
		Ram Offset 0x18360e050
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360CE90
		Ram Offset 0x18360e090
		Virtual Method Slot: 65535
