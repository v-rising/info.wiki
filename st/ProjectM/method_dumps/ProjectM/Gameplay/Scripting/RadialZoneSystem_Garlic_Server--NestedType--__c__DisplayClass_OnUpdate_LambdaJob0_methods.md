Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Transforms.LocalToWorld& localToWorld, Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.RadialZone_Environment_HitSpheres>& hitSpheres, ProjectM.Gameplay.Scripting.RadialZone_Environment_Data& radialZone)
		ulong local4 = 0
		ulong local5 = 0
		this.buffGuid = constant15

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 position = .Position
		    System.Single single = position.z
		    Unity.Collections.NativeList`1<System.Int32> cachedUsers = this.cachedUsers

		    .GetUsersInRadius()
		    ulong local16 = 0

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        System.Int32 item2 = .Item

		        System.Boolean boolean = .HasComponent(local16) //(Entity entity)

		        if (boolean != False)

		            ProjectM.CanFly item3 = .Item

		            System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		            if (boolean2 != False)
                        goto INSN_1846D53E3
                    endif
		        endif
                
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> charactersInArea = this.charactersInArea

		        System.Boolean boolean3 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>(charactersInArea, local16) //(NativeList`1 list, U value)

		        if (boolean3 != False)
                    goto INSN_1846D53E3
                endif

		        .Add(local16) //(T& value)

		        INSN_1846D53E3:
		        local16 += 1

		        System.Int32 length3 = .Length
		    endif
            
		    local5 += 1

		    System.Int32 length4 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/<>c__DisplayClass5_0& displayClass)
		ProjectM.Network.UserActivityGrid userActivityGrid = displayClass.userActivityGrid
		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> bitMaskGrid = displayClass.userActivityGrid.BitMaskGrid
		this.buffGuid = constant1
		this.userActivityGrid = userActivityGrid
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> userPositionFromUserIndex = displayClass.userActivityGrid.UserPositionFromUserIndex
		this.userActivityGrid.BitMaskGrid = bitMaskGrid
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntityFromUserIndex = displayClass.userActivityGrid.UserEntityFromUserIndex
		this.userActivityGrid.UserPositionFromUserIndex = userPositionFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> controlledEntityFromUserIndex = displayClass.userActivityGrid.ControlledEntityFromUserIndex
		this.userActivityGrid.UserEntityFromUserIndex = userEntityFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> userEntityNetworkIdFromUserIndex = displayClass.userActivityGrid.UserEntityNetworkIdFromUserIndex
		this.userActivityGrid.ControlledEntityFromUserIndex = controlledEntityFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> controlledEntityNetworkIdFromUserIndex = displayClass.userActivityGrid.ControlledEntityNetworkIdFromUserIndex
		this.userActivityGrid.UserEntityNetworkIdFromUserIndex = userEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> inputDataEntityNetworkIdFromUserIndex = displayClass.userActivityGrid.InputDataEntityNetworkIdFromUserIndex
		this.userActivityGrid.ControlledEntityNetworkIdFromUserIndex = controlledEntityNetworkIdFromUserIndex
		Unity.Mathematics.float2 offset = displayClass.userActivityGrid.Offset
		this.userActivityGrid.InputDataEntityNetworkIdFromUserIndex = inputDataEntityNetworkIdFromUserIndex
		Unity.Entities.LookupCache m_Cache = displayClass.getCanFly.m_Cache
		this.userActivityGrid.Offset = offset
		Unity.Collections.NativeList`1<System.Int32> cachedUsers = displayClass.cachedUsers
		this.cachedUsers = cachedUsers
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CanFly> getCanFly = displayClass.getCanFly
		this.getCanFly = getCanFly
		Unity.Collections.NativeList`1<Unity.Entities.Entity> charactersInArea = displayClass.charactersInArea
		this.getCanFly.m_Cache = m_Cache
		this.charactersInArea = charactersInArea
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/<>c__DisplayClass5_0& displayClass)
		ProjectM.Network.UserActivityGrid userActivityGrid = this.userActivityGrid
		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> bitMaskGrid = this.userActivityGrid.BitMaskGrid
		displayClass.buffGuid = constant1
		displayClass.userActivityGrid = userActivityGrid
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> userPositionFromUserIndex = this.userActivityGrid.UserPositionFromUserIndex
		displayClass.userActivityGrid.BitMaskGrid = bitMaskGrid
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntityFromUserIndex = this.userActivityGrid.UserEntityFromUserIndex
		displayClass.userActivityGrid.UserPositionFromUserIndex = userPositionFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> controlledEntityFromUserIndex = this.userActivityGrid.ControlledEntityFromUserIndex
		displayClass.userActivityGrid.UserEntityFromUserIndex = userEntityFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> userEntityNetworkIdFromUserIndex = this.userActivityGrid.UserEntityNetworkIdFromUserIndex
		displayClass.userActivityGrid.ControlledEntityFromUserIndex = controlledEntityFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> controlledEntityNetworkIdFromUserIndex = this.userActivityGrid.ControlledEntityNetworkIdFromUserIndex
		displayClass.userActivityGrid.UserEntityNetworkIdFromUserIndex = userEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> inputDataEntityNetworkIdFromUserIndex = this.userActivityGrid.InputDataEntityNetworkIdFromUserIndex
		displayClass.userActivityGrid.ControlledEntityNetworkIdFromUserIndex = controlledEntityNetworkIdFromUserIndex
		Unity.Mathematics.float2 offset = this.userActivityGrid.Offset
		displayClass.userActivityGrid.InputDataEntityNetworkIdFromUserIndex = inputDataEntityNetworkIdFromUserIndex
		Unity.Entities.LookupCache m_Cache = this.getCanFly.m_Cache
		displayClass.userActivityGrid.Offset = offset
		Unity.Collections.NativeList`1<System.Int32> cachedUsers = this.cachedUsers
		displayClass.cachedUsers = cachedUsers
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CanFly> getCanFly = this.getCanFly
		displayClass.getCanFly = getCanFly
		Unity.Collections.NativeList`1<Unity.Entities.Entity> charactersInArea = this.charactersInArea
		displayClass.getCanFly.m_Cache = m_Cache
		displayClass.charactersInArea = charactersInArea
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.LocalToWorld localToWorld = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Gameplay.Scripting.RadialZone_Environment_Data radialZone_Environment_Data = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server componentSystem, ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RadialZoneSystem_Garlic_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Scripting.RunWithoutJobSystem_00002D9E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Scripting.RadialZoneSystem_Garlic_Server/ProjectM.Gameplay.Scripting.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


