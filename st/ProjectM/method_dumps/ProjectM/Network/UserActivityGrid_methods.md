Type: UserActivityGrid


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	System.Boolean IsUserClose(Unity.Mathematics.float3 worldPosition)
		System.Single single = worldPosition.z
		 += single

		[instruction error - managed method being called is null]

		if ( < single)

		    [instruction error - managed method being called is null]
		    return single
		endif
        
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	ProjectM.Network.UserBitMask128 CalculateAllUserBitMask()
		ulong local1 = 0
		ulong local2 = 0

		if ("{il2cpp array field il2cppMethodInfo->}" > local1)

		    [instruction error - managed method being called is null]

		    if (local1 != 0)

		        .SetUserBit(local2) //(Int32 userIndex)
		    endif
            
		    local2 += 1
		    local2 += 8
		endif
        
		this.Grid = local1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	System.Boolean TryGetUserIndexFromEntity(Unity.Entities.Entity entity, System.Int32& index)
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntityFromUserIndex = this.UserEntityFromUserIndex

		System.Int32 int32 = Unity.Collections.NativeArrayExtensions.IndexOf<Unity.Entities.Entity, Unity.Entities.Entity>(userEntityFromUserIndex, entity) //(NativeArray`1 array, U value)
		index.m_value = int32
		System.Boolean local5 = int32 > -1
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	System.Void GetUsers(Unity.Mathematics.float3 worldPosition, Unity.Collections.NativeList`1<System.Int32> users)
		ulong local3 = 0

		users.Clear()
		System.Single single = worldPosition.z
		 += single

		[instruction error - managed method being called is null]

		if ( < single)
		    this += this

		    .GetUsers()

		    System.Int32 length = users.Length

		    System.Int32 item = users.Item

		    users.RemoveAt(length) //(Int32 index)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	System.Void GetUsersInRadius(Unity.Mathematics.float3 worldPosition, System.Single radius, Unity.Collections.NativeList`1<System.Int32> users)
		ulong local4 = 0

		users.Clear()

		if (radius > 4096)

		    UnityEngine.Debug.LogError("Tried to get users within a radius larger than Sync Radius! This is not allowed!") //(Object message)
		endif
        
		System.Single single = worldPosition.z
		 += single

		[instruction error - managed method being called is null]

		if ( >= single)
            goto INSN_184A87C6E
        endif
		this += this

		.GetUsers()

		System.Int32 length = users.Length

		System.Int32 item = users.Item
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> userPositionFromUserIndex = this.UserPositionFromUserIndex

		if (constant18 <= radius)
            goto INSN_184A87C5E
        endif

		users.RemoveAt(length) //(Int32 index)

		INSN_184A87C5E:

		INSN_184A87C6E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	ProjectM.Network.UserBitMask128 GetUsersAsUserBitMask(Unity.Mathematics.float3 worldPosition)
		 += 

		System.Int32 length = worldPosition.Length

		if ( < length)
		      = worldPosition.
		    worldPosition += worldPosition
		else
		    ulong local4 = 0
		endif
        
		this.Grid = local4
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	ProjectM.Network.UserBitMask128 GetUsersAsUserBitMask(Unity.Mathematics.float2 worldPosition)
		 += 

		[instruction error - managed method being called is null]

		if ( < )
		      = worldPosition.
		    worldPosition += worldPosition
		else
		    ulong local3 = 0
		endif
        
		this.Grid = local3
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	System.Boolean IsCellIndexWithinRange(System.Int32 cellIndex)
		ulong local2 = 0
		return local2

		[instruction error - managed method being called is null]
		System.Boolean local4 = cellIndex < local2
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	System.Boolean TryGetDistanceSqToClosestUser(Unity.Mathematics.float3 worldPosition, Unity.Collections.NativeList`1<System.Int32> users, System.Single& closestDistanceSq)
		ulong local4 = 0
		System.Single single = worldPosition.z
		 += single

		[instruction error - managed method being called is null]

		if ( < single)

		    [instruction error - managed method being called is null]

		    if (single != 0)
		        this += this

		        users.Clear()

		        .GetUsers()
		        ulong local11 = 0

		        System.Int32 length = users.Length

		        if (length > 0)

		            System.Int32 item = users.Item

		            if (constant16 > )
		                closestDistanceSq.m_value = 
		            endif
                    
		            local11 += 1

		            System.Int32 length2 = users.Length
		        endif
                
		    endif
            

		    if (local11 == length2)
                goto INSN_184A88062
            endif
		else
		    ulong local18 = 0
		endif
        
		return local18



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	System.Int32 GetCellIndex(Unity.Mathematics.float3 worldPosition)
		 += this
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	System.Int32 GetCellIndex(Unity.Mathematics.float2 worldPosition)
		 += this
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	Unity.Mathematics.float2 GetCellPosition2dFromIndex(System.Int32 index)
		System.Int32 cellSize = this.CellSize
		System.Int32 local3 = cellSize * index
		System.Int32 local4 = cellSize * index
		return index



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGrid
	System.Void GetCellsInRadius(Unity.Collections.NativeList`1<System.Int32> cells, Unity.Mathematics.float3 worldPosition, System.Single radius)
		ulong local4 = 0

		cells.Clear()
		System.Int32 cellCountOnEachAxis = this.CellCountOnEachAxis

		if (local4 < cellCountOnEachAxis)
		    System.Int32 1 = 1

		    if (local4 < cellCountOnEachAxis)
		        System.Int32 cellSize = this.CellSize
		        ulong local8 = 0
		        ulong local9 = 0
		        ulong local11 = 0
		        cellCountOnEachAxis = cellSize
		        System.Int32 local12 = cellCountOnEachAxis * local4
		        cellCountOnEachAxis = cellSize
		        System.Int32 local13 = cellCountOnEachAxis * local4
		        local12 += cellSize

		        if (radius != local11)
		            System.Int32 cellCountOnEachAxis2 = this.CellCountOnEachAxis
		            System.Int32 local15 = cellCountOnEachAxis2 * local4
		            local15 += local4

		            cells.Add()
		        endif
                
		        local4 += 1
		    endif
            
		    local4 += 1
		endif
        
		return


