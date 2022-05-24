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
                        goto INSN_182CA0C49
                    endif

		            this.HandleFloor()

		            INSN_182CA0C49:
		            ulong local16 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item == 0)
                        goto INSN_182CA0C75
                    endif

		            this.HandleFloor()

		            INSN_182CA0C75:
		            ulong local19 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item == 0)
                        goto INSN_182CA0CA1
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
                    goto INSN_182CA0D10
                endif

		        this.HandleFloor()

		        INSN_182CA0D10:
		        ulong local29 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item2 == 0)
                    goto INSN_182CA0D3C
                endif

		        this.HandleFloor()

		        INSN_182CA0D3C:
		        ulong local32 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item2 == 0)
                    goto INSN_182CA0D68
                endif

		        this.HandleFloor()

		        INSN_182CA0D68:
		        ulong local35 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item2 == 0)
                    goto INSN_182CA0D94
                endif

		        this.HandleFloor()

		        INSN_182CA0D94:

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
                                goto INSN_182CA1150
                            endif

		                    INSN_182CA1150:

		                    .SetComponent<ProjectM.Presentation.ShaderProperty_IsAlly>()

		                    .SetComponent<ProjectM.Presentation.ShaderProperty_IsAlly>()
		                    entity += local12

		                    this.Add()
		                    entity += local12

		                    if (isAllies == False)
                                goto INSN_182CA133D
                            endif

		                    if (entity == 1)
                                goto INSN_182CA12BE
                            endif

		                    if (entity == 2)
                                goto INSN_182CA1231
                            endif

		                    if (entity == 3)
                                goto INSN_182CA11E8
                            endif

		                    INSN_182CA11E8:

		                    if (local12 == 0)
                                goto INSN_182CA1225
                            endif

		                    if (local12 == 0)
                                goto INSN_182CA1219
                            endif

		                    if (local12 == 0)
                                goto INSN_182CA120D
                            endif

		                    INSN_182CA120D:

		                    INSN_182CA1219:

		                    INSN_182CA1225:

		                    INSN_182CA1231:

		                    if (local12 != 1)
                                goto INSN_182CA124C
                            endif

		                    if (local12 != null)
                                goto INSN_182CA124C
                            endif

		                    INSN_182CA124C:

		                    if (local12 != 1)
                                goto INSN_182CA1267
                            endif

		                    if (local12 != null)
                                goto INSN_182CA1281
                            endif

		                    INSN_182CA1267:

		                    if (local12 != 1)
                                goto INSN_182CA1281
                            endif

		                    if (local12 != null)
                                goto INSN_182CA1299
                            endif

		                    INSN_182CA1281:

		                    if (local12 != 1)
                                goto INSN_182CA1299
                            endif

		                    if (local12 != null)
                                goto INSN_182CA12B1
                            endif

		                    INSN_182CA1299:

		                    if (local12 != 1)
                                goto INSN_182CA12B1
                            endif

		                    if (local12 != null)
                                goto INSN_182CA12B1
                            endif

		                    INSN_182CA12B1:

		                    INSN_182CA12BE:

		                    if (local12 == 1)
                                goto INSN_182CA12FA
                            endif

		                    if (local12 == 1)
                                goto INSN_182CA12F1
                            endif

		                    if (local12 == 1)
                                goto INSN_182CA12E8
                            endif

		                    INSN_182CA12E8:

		                    INSN_182CA12F1:

		                    INSN_182CA12FA:

		                    .Add()

		                    if (isAllies == True)
                                goto INSN_182CA131F
                            endif

		                    if (isAllies != False)
                                goto INSN_182CA137C
                            endif

		                    INSN_182CA131F:

		                    System.Boolean boolean2 = .HasComponent()

		                    if (boolean2 != False)
                                goto INSN_182CA137C
                            endif

		                    INSN_182CA133D:

		                    .Add()

		                    System.Boolean boolean3 = .HasComponent()

		                    if (boolean3 == False)
                                goto INSN_182CA137C
                            endif

		                    INSN_182CA137C:

		                    .Add()
		                endif
                        
		                return


