Type: HandleTerritoryFloorEventsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.HandleTerritoryFloorEventsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> entityEventType = this.EntityEventType

		Unity.Collections.NativeArray`1<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>> nativeArray2 = .GetNativeArray<ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>>()
		ulong local11 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    local7 -= local12

		    this.HandleFloorAndNeighbours()
		    local11 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.HandleTerritoryFloorEventsJob
	System.Void HandleFloorAndNeighbours(Unity.Entities.Entity& eventEntity, ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent<ProjectM.CastleBuilding.CastleFloor,ProjectM.TilePosition>& entityEvent)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 != False)

		            T item = .Item
		            ulong local7 = 0
		              = .
		              = .

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item != 0)

		                this.HandleFloor()
		            endif
                    
		            ulong local13 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item == 0)
                        goto INSN_184BE4509
                    endif

		            this.HandleFloor()

		            INSN_184BE4509:
		            ulong local16 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item == 0)
                        goto INSN_184BE4535
                    endif

		            this.HandleFloor()

		            INSN_184BE4535:
		            ulong local19 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item == 0)
                        goto INSN_184BE4561
                    endif

		            this.HandleFloor()
		        endif
                

		        T item2 = .Item
		        ulong local23 = 0
		          = .
		          = .

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item2 == 0)
                    goto INSN_184BE45D0
                endif

		        this.HandleFloor()

		        INSN_184BE45D0:
		        ulong local29 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item2 == 0)
                    goto INSN_184BE45FC
                endif

		        this.HandleFloor()

		        INSN_184BE45FC:
		        ulong local32 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item2 == 0)
                    goto INSN_184BE4628
                endif

		        this.HandleFloor()

		        INSN_184BE4628:
		        ulong local35 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item2 == 0)
                    goto INSN_184BE4654
                endif

		        this.HandleFloor()

		        INSN_184BE4654:

		        this.HandleFloor()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.HandleTerritoryFloorEventsJob
	System.Void HandleFloor(Unity.Entities.Entity entity)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		    ulong local6 = 0
		      = .
		      = .
		      = .

		    Unity.Entities.Entity neighbourFloor = .GetNeighbourFloor(local6) //(CardinalDirection direction)
		    ulong local9 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Int64 local12 = 1
		    System.UInt32 local14 = local12 + 1

		    Unity.Entities.Entity neighbourFloor2 = .GetNeighbourFloor()
		    ulong local16 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity neighbourFloor3 = .GetNeighbourFloor()
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity neighbourFloor4 = .GetNeighbourFloor()
		    ulong local26 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    T item2 = neighbourFloor4.Item
		      = .

		    if (item2 != 0)

		        T item3 = .Item
		          = .

		        if (item3 != 0)

		            if (item3 != 0)

		                if (item3 != 0)

		                    if (item3 == 1)
		                    else
		                    else
		                    endif
                            

		                    T item4 = .Item

		                    .SetComponent<ProjectM.Presentation.ShaderProperty_DrawLine>()
		                    Unity.Entities.Entity localPlayerEntity = this.LocalPlayerEntity

		                    System.Boolean isAllies = .IsAllies(entity, localPlayerEntity) //(Entity selfEntity, Entity targetEntity)

		                    if (isAllies == False)
                                goto INSN_184BE4A10
                            endif

		                    INSN_184BE4A10:

		                    .SetComponent<ProjectM.Presentation.ShaderProperty_IsAlly>()

		                    .SetComponent<ProjectM.Presentation.ShaderProperty_IsAlly>()
		                    entity += local12

		                    this.Add()
		                    entity += local12

		                    if (isAllies == False)
                                goto INSN_184BE4BFD
                            endif

		                    if (entity == 1)
                                goto INSN_184BE4B7E
                            endif

		                    if (entity == 2)
                                goto INSN_184BE4AF1
                            endif

		                    if (entity == 3)
                                goto INSN_184BE4AA8
                            endif

		                    INSN_184BE4AA8:

		                    if (local12 == 0)
                                goto INSN_184BE4AE5
                            endif

		                    if (local12 == 0)
                                goto INSN_184BE4AD9
                            endif

		                    if (local12 == 0)
                                goto INSN_184BE4ACD
                            endif

		                    INSN_184BE4ACD:

		                    INSN_184BE4AD9:

		                    INSN_184BE4AE5:

		                    INSN_184BE4AF1:

		                    if (local12 != 1)
                                goto INSN_184BE4B0C
                            endif

		                    if (local12 != null)
                                goto INSN_184BE4B0C
                            endif

		                    INSN_184BE4B0C:

		                    if (local12 != 1)
                                goto INSN_184BE4B27
                            endif

		                    if (local12 != null)
                                goto INSN_184BE4B41
                            endif

		                    INSN_184BE4B27:

		                    if (local12 != 1)
                                goto INSN_184BE4B41
                            endif

		                    if (local12 != null)
                                goto INSN_184BE4B59
                            endif

		                    INSN_184BE4B41:

		                    if (local12 != 1)
                                goto INSN_184BE4B59
                            endif

		                    if (local12 != null)
                                goto INSN_184BE4B71
                            endif

		                    INSN_184BE4B59:

		                    if (local12 != 1)
                                goto INSN_184BE4B71
                            endif

		                    if (local12 != null)
                                goto INSN_184BE4B71
                            endif

		                    INSN_184BE4B71:

		                    INSN_184BE4B7E:

		                    if (local12 == 1)
                                goto INSN_184BE4BBA
                            endif

		                    if (local12 == 1)
                                goto INSN_184BE4BB1
                            endif

		                    if (local12 == 1)
                                goto INSN_184BE4BA8
                            endif

		                    INSN_184BE4BA8:

		                    INSN_184BE4BB1:

		                    INSN_184BE4BBA:

		                    .Add()

		                    if (isAllies == True)
                                goto INSN_184BE4BDF
                            endif

		                    if (isAllies != False)
                                goto INSN_184BE4C3C
                            endif

		                    INSN_184BE4BDF:

		                    System.Boolean boolean2 = .HasComponent()

		                    if (boolean2 != False)
                                goto INSN_184BE4C3C
                            endif

		                    INSN_184BE4BFD:

		                    .Add()

		                    System.Boolean boolean3 = .HasComponent()

		                    if (boolean3 == False)
                                goto INSN_184BE4C3C
                            endif

		                    INSN_184BE4C3C:

		                    .Add()
		                endif
                        
		                return


