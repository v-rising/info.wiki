Type: TransitionJob


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/TransitionJob
	System.Void Execute(ProjectM.SpawnChainTransitionEvent& transitionEvent)
		ulong local2 = 0
		System.Int64 local3 = 136
		ulong local4 = 0
		ulong local5 = 0

		ProjectM.SpawnChainTransitionSystem/TransitionJob/TransitionResultData local6 = .PrepareSpawn()
		System.Int64 local7 = 2
		this.GetSpawnChainInstance = constant14
		this.GetSpawnChainInstance = 
		this.GetSpawnChainInstance = constant14
		this.GetSpawnChainInstance = 
		this.GetSpawnChainInstance = constant14
		this.GetSpawnChainInstance = 
		this.GetSpawnChainInstance = constant14
		this.GetSpawnChainInstance = 
		this.GetSpawnChainInstance = constant14
		this.GetSpawnChainInstance = 
		this.GetSpawnChainInstance = constant14
		this.GetSpawnChainInstance = 
		this.GetSpawnChainInstance = constant15
		System.Nullable`1<ProjectM.Team> local8 = local6.PlacementResult.UserTeam
		this.GetSpawnChainInstance = constant16
		this.GetSpawnChainInstance = local8
		this.GetSpawnChainInstance = constant16
		this.GetSpawnChainInstance = local8
		this.GetSpawnChainInstance = constant16
		this.GetSpawnChainInstance = local8
		this.GetSpawnChainInstance = constant16
		this.GetSpawnChainInstance = local8
		this.GetSpawnChainInstance = constant16
		this.GetSpawnChainInstance = local8
		this.GetSpawnChainInstance = constant16
		this.GetSpawnChainInstance = local8
		this.GetSpawnChainInstance = constant17
		System.Nullable`1<ProjectM.Team> local9 = local6.PlacementResult.UserTeam
		this.GetSpawnChainInstance = constant19
		this.GetSpawnChainInstance = local9
		this.GetSpawnChainInstance = constant19
		this.GetSpawnChainInstance = local9
		this.GetSpawnChainInstance = constant19
		this.GetSpawnChainInstance = local9
		this.GetSpawnChainInstance = constant19
		this.GetSpawnChainInstance = local9
		this.GetSpawnChainInstance = constant19
		this.GetSpawnChainInstance = local9
		this.GetSpawnChainInstance = constant19
		this.GetSpawnChainInstance = local9
		this.GetSpawnChainInstance = constant20
		System.Nullable`1<ProjectM.Team> local10 = local6.PlacementResult.UserTeam
		this.GetSpawnChainInstance = constant23
		this.GetSpawnChainInstance = local10
		this.GetSpawnChainInstance = constant23
		this.GetSpawnChainInstance = local10
		this.GetSpawnChainInstance = constant23
		this.GetSpawnChainInstance = local10
		this.GetSpawnChainInstance = constant23
		this.GetSpawnChainInstance = local10
		ulong local11 = 0
		this.GetSpawnChainInstance = constant23
		this.GetSpawnChainInstance = local10
		this.GetSpawnChainInstance = constant23
		this.GetSpawnChainInstance = local10
		this.GetSpawnChainInstance = constant20

		this.UpdateActiveChainElementBasedOnResult()
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.NetworkedSpawnChainChild> local12 = this.GetNetworkedSpawnChainChild
		Unity.Entities.LookupCache local13 = this.GetNetworkedSpawnChainChild.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.StaticTransformCompatible> local14 = this.PlacementJobParams.GetStaticTransformCompatible
		Unity.Entities.LookupCache local15 = this.PlacementJobParams.GetStaticTransformCompatible.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.StaticTransformIndex> local16 = this.GetStaticTransformIndex
		Unity.Entities.LookupCache local17 = this.GetStaticTransformIndex.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AutoChainInstanceData> local18 = this.GetAutoChainInstanceData
		Unity.Entities.LookupCache local19 = this.GetAutoChainInstanceData.m_Cache

		System.Boolean local20 = .HasComponent()

		if (local20 == False)
		    ulong local21 = 0
		else

		    System.Boolean local22 = .HasComponent()
		    ulong local23 = 0
		    System.Boolean local24 = local22 == False
		endif
        

		if (local22 != False)
            goto INSN_181C16747
        endif

		if (local24 == False)
            goto INSN_181C16579
        endif
		EntityCommandBufferSafe local25 = this.PlacementJobParams.DestroyCommandBuffer
		ulong local26 = 0
		System.Int64 local27 = 16

		ProjectM.Shared.DestroyUtility.Destroy()

		INSN_181C16579:
		Unity.Entities.Entity local28 = transitionEvent.SpawnChain
		ulong local29 = 0

		Unity.Mathematics.float3 local30 = MathExtensions.GetPosition()
		ulong local31 = 0
		System.Single local32 = local30.z

		Unity.Mathematics.quaternion local33 = MathExtensions.GetRotation()
		EntityCommandBufferSafe local35 = this.PlacementJobParams.SpawnCommandBuffer

		ProjectM.SpawnChainTransitionSystem.SpawnChainPrefabInstance()

		INSN_181C16747:

		if (local28 == 0)
            goto INSN_181C16789
        endif

		System.Boolean local38 = this.HasComponent()

		if (local38 != False)
            goto INSN_181C16789
        endif
		EntityCommandBufferSafe local39 = this.PlacementJobParams.DestroyCommandBuffer
		ulong local40 = 0
		System.Int64 local41 = 16

		ProjectM.Shared.DestroyUtility.Destroy()

		INSN_181C16789:
		ulong local42 = 0
		ulong local43 = 0

		ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData local44 = .CreateApplyPlacementJobData()
		System.Int32 7 = 7
		  = local44.



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/TransitionJob
	System.Void UpdateActiveChainElementBasedOnResult(ProjectM.SpawnChainTransitionSystem/TransitionJob/TransitionResultData transitionResult)
		System.Int64 local2 = 2

		if ( != local2)

		    if ( == local2)
		        ulong local5 = 0

		        [instruction error - managed method being called is null]

		        .set_Item()

		        Unity.Entities.Entity entity = .CreateEntity()

		        if ( != local2)
                    goto INSN_181C184C0
                endif

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        if ( != local2)
                    goto INSN_181C18590
                endif

		        if ( != local2)
                    goto INSN_181C1870F
                endif

		        if ( != local2)
                    goto INSN_181C18620
                endif

		        System.Boolean boolean = .HasComponent()

		        if (boolean != False)
                    goto INSN_181C1870F
                endif

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 == False)
                    goto INSN_181C186EF
                endif

		        .SetComponent<ProjectM.PlacementDestroyData>()

		        INSN_181C186EF:
		        EntityCommandBufferSafe destroyCommandBuffer = this.PlacementJobParams.DestroyCommandBuffer

		        ProjectM.Shared.DestroyUtility.Destroy()

		        INSN_181C1870F:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/TransitionJob
	ProjectM.SpawnChainTransitionSystem/TransitionJob/TransitionResultData PrepareSpawn(ProjectM.SpawnChainTransitionEvent& transitionEvent)
		ulong local4 = 0
		ulong local17 = 0

		System.Boolean isValidTransitionRequest = transitionEvent.IsValidTransitionRequest()

		if (isValidTransitionRequest != False)

		    System.Boolean boolean = transitionEvent.HasComponent(local17) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = transitionEvent.HasComponent(local17) //(Entity entity)

		        if (boolean2 != False)

		            System.Boolean boolean3 = transitionEvent.HasComponent(local17) //(Entity entity)

		            if (boolean3 != False)

		                ProjectM.SpawnChainData/SpawnChainConstants item = transitionEvent.Item

		                ProjectM.SpawnChainData/SpawnChainInstance item2 = transitionEvent.Item

		                ProjectM.SpawnChainData/SpawnChainInstance item3 = transitionEvent.Item
		                  = item3.

		                ProjectM.SpawnChainData/SpawnChainInstance item4 = transitionEvent.Item

		                ..ctor(local17) //(quaternion q)
		                ulong local30 = 0
		                System.Int32 2 = 2

		                System.Boolean boolean4 = transitionEvent.TryGetPrefabToSpawn()

		                if (boolean4 == False)

		                    System.Boolean boolean5 = transitionEvent.TryGetPrefabToSpawn()

		                    if (boolean5 == False)
                                goto INSN_181C177F1
                            endif
		                endif
                        

		                System.Boolean boolean6 = transitionEvent.HasComponent(local17) //(Entity entity)

		                if (boolean6 == False)
                            goto INSN_181C17A7C
                        endif
		                ulong local40 = 0

		                [instruction error - managed method being called is null]

		                System.Boolean boolean7 = transitionEvent.HasComponent(local17) //(Entity entity)
		                ulong local42 = 0

		                [instruction error - managed method being called is null]

		                Unity.Mathematics.float3 position = MathExtensions.GetPosition(local42) //(float4x4 matrix)

		                Unity.Mathematics.quaternion rotation = MathExtensions.GetRotation(local42) //(float4x4 matrix)

		                ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()

		                ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData jobData = local42.CreateGetPlacementJobData()
		                ulong local61 = 0

		                ProjectM.CastleBuilding.Placement.PlacementResult result = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetResult(local42, jobData) //(Operation& operation, JobData& jobData)
		                local42.m_value = constant53
		                System.Boolean has_value = result.UserTeam.has_value
		                local42. = has_value
		                  = result.
		                local42. = constant53
		                Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = result.TileModelsToCreate
		                local42. = tileModelsToCreate
		                Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = result.TileModelsToMove
		                local42. = tileModelsToMove
		                Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = result.TileModelsToBlock
		                local42. = tileModelsToBlock
		                Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = result.BlockReasonsPerBlockedTileModel
		                local42. = blockReasonsPerBlockedTileModel
		                Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = result.TileModelsToDestroy
		                local42. = tileModelsToDestroy
		                Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = result.TileModelsToAttach
		                local42. = tileModelsToAttach
		                Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = result.TileModelsToDetach
		                local42. = tileModelsToDetach

		                System.Int32 length = local42.Length

		                System.Int32 length2 = local42.Length

		                if (length2 != 0)
                            goto INSN_181C17868
                        endif
		                ulong local74 = 0

		                System.Int32 length3 = local42.get_Length(local42) //()
		                  = length3.

		                System.Int32 length4 = local42.Length
		                System.Boolean local77 = length4 > 0

		                if (length4 <= 0)
                            goto INSN_181C177AA
                        endif
		                ulong local79 = 0

		                System.Boolean boolean8 = local42.TryGetFirstValue(local79, local74, local61) //(TKey key, TValue& item, NativeMultiHashMapIterator`1& it)

		                if (boolean8 == False)
                            goto INSN_181C177AA
                        endif

		                INSN_181C177AA:

		                boolean7.Add(local79) //(T& value)

		                boolean7.Dispose()

		                boolean7..ctor(local4) //(T value)

		                INSN_181C177F1:
		                System.Int32 128 = 128
		                  = boolean8.
		                  = boolean8.
		                  = boolean8.
		                  = boolean8.
		                  = boolean8.
		                  = boolean8.
		                  = boolean8.

		                if (boolean8 != False)
                            goto INSN_181C17810
                        endif

		                INSN_181C17868:
		                  = boolean8.
		                  = boolean8.
		                  = boolean8.
		                  = boolean8.
		                  = boolean8.
		                  = boolean8.
		                  = boolean8.
		                  = boolean8.
		                  = boolean8.

		                Unity.Mathematics.float3 position2 = MathExtensions.GetPosition()
		                System.Single single = position2.z

		                .Add(local4) //(T& value)
		                System.Int32 128 = 128
		                  = single.
		                  = single.
		                  = single.
		                  = single.
		                  = single.
		                  = single.
		                  = single.

		                if (boolean8 != False)
                            goto INSN_181C17990
                        endif
		                  = single.
		                  = single.
		                  = single.
		                  = single.
		                return local4

		                INSN_181C17A7C:

		                Unity.Mathematics.float3 position3 = MathExtensions.GetPosition()
		                System.Single single2 = position3.z

		                boolean7.Add(local4) //(T& value)
		                System.Int32 128 = 128
		                  = single2.
		                  = single2.
		                  = single2.
		                  = single2.
		                  = single2.
		                  = single2.
		                  = single2.

		                if (boolean8 != False)
                            goto INSN_181C17B30
                        endif

		                Unity.Mathematics.float3 position4 = MathExtensions.GetPosition()
		                ulong local94 = 0

		                System.Int64 workingSet = System.Environment.WorkingSet

		                boolean7.Add(local4) //(T& value)
		                System.Int32 128 = 128
		                  = workingSet.
		                  = workingSet.
		                  = workingSet.
		                  = workingSet.
		                  = workingSet.
		                  = workingSet.
		                  = workingSet.

		                if (boolean8 != False)
                            goto INSN_181C17C30
                        endif
		                  = workingSet.
		                  = workingSet.
		                  = workingSet.
		                  = workingSet.
		            endif
                    
		              = isValidTransitionRequest.
		            this.GetSpawnChainInstance = constant91
		              = isValidTransitionRequest.
		            this.GetSpawnChainInstance = 
		              = isValidTransitionRequest.
		            this.GetSpawnChainInstance = constant91
		              = isValidTransitionRequest.
		            this.GetSpawnChainInstance = 
		              = isValidTransitionRequest.
		            this.GetSpawnChainInstance = constant91
		              = isValidTransitionRequest.
		            this.GetSpawnChainInstance = 
		              = isValidTransitionRequest.
		            this.GetSpawnChainInstance = constant91
		            this.GetSpawnChainInstance = 

		            if (boolean8 != False)
                        goto INSN_181C17CD0
                    endif
		              = isValidTransitionRequest.
		            this.GetSpawnChainInstance = constant92
		              = isValidTransitionRequest.
		            this.GetSpawnChainInstance = 
		              = isValidTransitionRequest.
		              = isValidTransitionRequest.
		            this.GetSpawnChainInstance = constant92
		            this.GetSpawnChainInstance = 
		            this.GetSpawnChainInstance = isValidTransitionRequest



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/TransitionJob
	System.Boolean IsValidTransitionRequest(ProjectM.SpawnChainTransitionEvent transitionEvent, Unity.Entities.Entity& activeEntity)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        ProjectM.SpawnChainData/SpawnChainConstants item = .Item
		          = item.
		        System.Int32 fromSpawnChainElementIndex = transitionEvent.FromSpawnChainElementIndex

		        [instruction error - managed method being called is null]

		        if (fromSpawnChainElementIndex == 0)

		            ProjectM.SpawnChainData/SpawnChainConstants item2 = .Item

		            ProjectM.SpawnChainBlobAsset value = .Value

		            if (constant22 < )

		                System.Boolean boolean3 = .HasComponent()

		                if (boolean3 == False)
		                    ulong local19 = 0

		                    [instruction error - managed method being called is null]
		                endif
                        
		                activeEntity.Index = transitionEvent
		            else
		                ulong local20 = 0
		                activeEntity.Index = local20
		            endif
                    
		            return local20



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainTransitionSystem/TransitionJob
	System.Boolean TryGetPrefabToSpawn(ProjectM.SpawnChainData/TransitionId transitionId, ProjectM.SpawnChainTransitionEvent& transitionEvent, ProjectM.SpawnChainData/SpawnChainConstants chainConstants, ProjectM.SpawnChainData/SpawnChainInstance& chainInstance, Unity.Mathematics.float4x4 localToWorld, System.Nullable`1<System.Int32> lastFailedImportance, System.Int32& importance, ProjectM.SpawnChainTransitionSystem/TransitionJob/TransitionResultData/PrefabToSpawnData& prefabToSpawn)
		ulong local9 = 0
		ulong local12 = 0
		ulong local13 = 0

		System.Boolean boolean = transitionId.Equals(local13) //(TransitionId other)

		if (boolean == False)
		    System.Int32 multiStepStartChainElementIndex = transitionEvent.MultiStepStartChainElementIndex
		    ulong local19 = 0

		    ProjectM.SpawnChainBlobAsset value = transitionId.Value
		    ulong local21 = 0

		    ProjectM.SpawnChainBlobAsset/ChainElement item = value.Item

		    if ( > local21)
		        ulong local23 = 0

		        ProjectM.SpawnChainBlobAsset/ChainElement item2 = value.Item

		        ProjectM.SpawnChainBlobAsset/ChainElementTransition item3 = item2.Item
		          = item3.
		        System.Boolean endOfChainTransition = item3.EndOfChainTransition
		          = item3.

		        [instruction error - managed method being called is null]

		        if (item3 != 0)

		            System.Int32 value2 = .Value

		            ProjectM.SpawnChainBlobAsset/ChainElement item4 = value.Item
		            ProjectM.PrefabGUID prefabType = item4.PrefabType

		            System.Boolean boolean2 = value.TryGetValue(prefabType, local9) //(TKey key, TValue& item)

		            if (boolean2 != False)

		                if (constant32 > )
		                endif
                        

		                if (value.MainElementIndex != local9)
                            goto INSN_181C18082
                        endif

		                if (item4.UseAutoTransition == False)
                            goto INSN_181C18082
                        endif
		                System.Single transitionAfterDuration = item4.AutoTransitionData.TransitionAfterDuration

		                if (transitionAfterDuration <= local23)
                            goto INSN_181C18082
                        endif

		                INSN_181C18082:

		                if (constant34 == 0)
                            goto INSN_181C180C1
                        endif

		                INSN_181C180C1:
		                System.Boolean local35 = endOfChainTransition != False
		                ulong local36 = 0

		                if (item4.UseAutoTransition == local36)
                            goto INSN_181C1813C
                        endif
		                  = item4.
		                System.Single transitionAfterDuration2 = item4.AutoTransitionData.TransitionAfterDuration

		                value..ctor(prefabType) //(T value)

		                INSN_181C1813C:
		            else
		                ProjectM.PrefabGUID prefabType2 = item2.PrefabType

		                System.String string = System.String.Format("MISSING CHAIN ELEMENT PREFAB {0}", prefabType2) //(String format, Object arg0)

		                UnityEngine.Debug.LogError(string) //(Object message)
		            endif
                    
		        endif
                
		        local21 += 1

		        ProjectM.SpawnChainBlobAsset/ChainElement item5 = value.Item
		    endif
            
		    return local19
		endif
        
		ulong local45 = 0
		return local45


