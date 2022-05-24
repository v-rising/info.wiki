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
		File Offset 0x0474C9E0
		Ram Offset 0x18474d5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: CalculateAllUserBitMask:
		Accessibility: Public
		Return Type: ProjectM.Network.UserBitMask128
		File Offset 0x04A86960
		Ram Offset 0x184a87560
		Virtual Method Slot: 65535

	Method: TryGetUserIndexFromEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A87480
		Ram Offset 0x184a88080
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
		File Offset 0x04A87090
		Ram Offset 0x184a87c90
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
		File Offset 0x04A86E80
		Ram Offset 0x184a87a80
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
		File Offset 0x04A86DD0
		Ram Offset 0x184a879d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetUsersAsUserBitMask:
		Accessibility: Public
		Return Type: ProjectM.Network.UserBitMask128
		File Offset 0x046C8020
		Ram Offset 0x1846c8c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: IsCellIndexWithinRange:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A87250
		Ram Offset 0x184a87e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cellIndex
			Type: System.Int32
			Default Value: 
	Method: TryGetDistanceSqToClosestUser:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A87280
		Ram Offset 0x184a87e80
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
		File Offset 0x04A86A00
		Ram Offset 0x184a87600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetCellIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04A86A40
		Ram Offset 0x184a87640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: GetCellPosition2dFromIndex:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x04A86A90
		Ram Offset 0x184a87690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetCellsInRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A86AE0
		Ram Offset 0x184a876e0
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