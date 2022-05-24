Type: ProjectM.Network.UserActivityGrid:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Grid
		Type: Unity.Collections.NativeBitArray
		Offset in Defining Type: 0x0
		Has Default: False

	Field: BitMaskGrid
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: UserPositionFromUserIndex
		Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float2>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UserEntityFromUserIndex
		Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ControlledEntityFromUserIndex
		Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: UserEntityNetworkIdFromUserIndex
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ControlledEntityNetworkIdFromUserIndex
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: InputDataEntityNetworkIdFromUserIndex
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Offset
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x80
		Has Default: False

	Field: CellSize
		Type: System.Int32
		Offset in Defining Type: 0x88
		Has Default: False

	Field: CellCountOnEachAxis
		Type: System.Int32
		Offset in Defining Type: 0x8C
		Has Default: False

	Method: IsUserClose:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C28280
		Ram Offset 0x181c29480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: CalculateAllUserBitMask:
		Accessibility: Public
		Return Type: ProjectM.Network.UserBitMask128
		File Offset 0x026D7910
		Ram Offset 0x1826d8b10
		Virtual Method Slot: 65535

	Method: TryGetUserIndexFromEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x026D84E0
		Ram Offset 0x1826d96e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D80F0
		Ram Offset 0x1826d92f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: users
			Type: Unity.Collections.NativeList`1<System.Int32>
			Default Value: 
	Method: GetUsersInRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D7EE0
		Ram Offset 0x1826d90e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: users
			Type: Unity.Collections.NativeList`1<System.Int32>
			Default Value: 
	Method: GetUsersAsUserBitMask:
		Accessibility: Public
		Return Type: ProjectM.Network.UserBitMask128
		File Offset 0x026D7E30
		Ram Offset 0x1826d9030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetUsersAsUserBitMask:
		Accessibility: Public
		Return Type: ProjectM.Network.UserBitMask128
		File Offset 0x026D7D80
		Ram Offset 0x1826d8f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: IsCellIndexWithinRange:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x026D82B0
		Ram Offset 0x1826d94b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cellIndex
			Type: System.Int32
			Default Value: 
	Method: TryGetDistanceSqToClosestUser:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x026D82E0
		Ram Offset 0x1826d94e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: users
			Type: Unity.Collections.NativeList`1<System.Int32>
			Default Value: 
		Parameter 2:
			Name: closestDistanceSq
			Type: System.Single
			Default Value: 
	Method: GetCellIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x026D79B0
		Ram Offset 0x1826d8bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetCellIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x026D79F0
		Ram Offset 0x1826d8bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: GetCellPosition2dFromIndex:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x026D7A40
		Ram Offset 0x1826d8c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetCellsInRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026D7A90
		Ram Offset 0x1826d8c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cells
			Type: Unity.Collections.NativeList`1<System.Int32>
			Default Value: 
		Parameter 1:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: radius
			Type: System.Single
			Default Value: 