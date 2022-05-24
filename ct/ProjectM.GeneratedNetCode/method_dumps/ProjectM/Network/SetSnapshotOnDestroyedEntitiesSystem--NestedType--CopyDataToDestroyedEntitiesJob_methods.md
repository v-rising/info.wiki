Type: CopyDataToDestroyedEntitiesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem/CopyDataToDestroyedEntitiesJob
	System.Void CopyBuffer(Unity.Entities.Entity sourceEntity, Unity.Entities.Entity targetEntity, Unity.Entities.BufferFromEntity`1<T> getBuffer)
		ulong local4 = 0

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		  = sourceEntity.

		.CopyFrom()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem/CopyDataToDestroyedEntitiesJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()

		Unity.Collections.NativeArray`1<ProjectM.Network.DestroyedEntity> nativeArray2 = .GetNativeArray<ProjectM.Network.DestroyedEntity>()

		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkSnapshot> nativeArray3 = .GetNativeArray<ProjectM.Network.NetworkSnapshot>()

		System.Int32 chunkEntityCount = chunk.ChunkEntityCount

		if (chunkEntityCount != )
		    System.Int64 local13 = 4
		    System.Object[] local14 = new System.Object[4]

		    if (local15 != 0)

		        if (local15 == 0)
                    goto INSN_181410FBA
                endif
		    endif
            
		    local14[0] = local15

		    if (local16 == 0)
                goto INSN_181410BB4
            endif

		    if (local16 == 0)
                goto INSN_181410FDA
            endif

		    INSN_181410BB4:
		    local14[1] = local16

		    if (local17 == 0)
                goto INSN_181410C03
            endif

		    if (local17 == 0)
                goto INSN_181410FFA
            endif

		    INSN_181410C03:
		    local14[2] = local17

		    System.Int32 chunkEntityCount2 = chunk.ChunkEntityCount

		    if (local20 == 0)
                goto INSN_181410C59
            endif

		    if (local20 == 0)
                goto INSN_18141101A
            endif

		    INSN_181410C59:
		    local14[3] = local20

		    System.String string = System.String.Format("Seemingly encountered a broken entity chunk! destroyedEntities.Length: {0} snapshotTypes.Length: {1} destroyedEntityDatas.Length: {2} chunk.ChunkEntityCount: {3}", local14) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		ulong local25 = 0

		System.Int32 chunkEntityCount3 = chunk.ChunkEntityCount

		if (chunkEntityCount3 <= 0)
            goto INSN_181410F9F
        endif

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)
            goto INSN_181410D44
        endif

		this.CopySnapshotData()

		INSN_181410D44:
		System.Int64 local29 = 7
		System.Object[] local30 = new System.Object[7]
		local30[0] = local31
		local30[1] = local32
		local30[2] = local33
		local30[3] = local34
		local30[4] = local35
		local30[5] = local36

		System.Int32 chunkEntityCount4 = chunk.ChunkEntityCount
		local30[6] = local39

		System.String string2 = System.String.Format("Could not find source entity in NetworkIdLookupMap for NetworkId {0}, {1} ({2}). destroyedEntities.Length: {3} snapshotTypes.Length: {4} destroyedEntityDatas.Length: {5} chunk.ChunkEntityCount: {6}", local30) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		local25 += 1
		 += 28
		 += 8
		 += 2

		System.Int32 chunkEntityCount5 = chunk.ChunkEntityCount

		INSN_181410F9F:
		return
		throw new System.NullReferenceException()

		INSN_181410FBA:

		INSN_181410FDA:

		INSN_181410FFA:

		INSN_18141101A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetSnapshotOnDestroyedEntitiesSystem/CopyDataToDestroyedEntitiesJob
	System.Void CopySnapshotData(Unity.Entities.Entity sourceEntity, Unity.Entities.Entity targetEntity, ProjectM.Network.NetworkSnapshot snapshotType)

		ProjectM.Network.NetworkedSettings item = .Item

		.set_Item(targetEntity, item) //(Entity entity, T value)

		ProjectM.Network.FrameChanged item2 = .Item
		System.Int32 local6 = item2.Value

		.set_Item(targetEntity, local6) //(Entity entity, T value)
		  = this.

		this.CopyBuffer<ProjectM.Network.SnapshotFrameChangedBuffer>()
		  = this.

		this.CopyBuffer<ProjectM.Network.NetSnapshot>()
		System.Int64 local11 = 140

		if (snapshotType > local11)
		    System.Int64 local12 = 164

		    if (snapshotType > local12)
		        System.Int64 local13 = 181

		        if (snapshotType > local13)

		            if (snapshotType <= 56)
		                this += constant45
		                  = this.
		                  = this.

		                this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		                  = this.
		                  = this.

		                this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		                  = this.
		                  = this.

		                this.CopyBuffer<ProjectM.Network.Snapshot_InventoryBuffer>()
		                  = this.
		                  = this.

		                this.CopyBuffer<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>()
		                  = this.
		                  = this.

		                this.CopyBuffer<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>()
		                  = this.
		                  = this.

		                this.CopyBuffer<ProjectM.Network.Snapshot_FollowerBuffer>()
		            else
		                System.Int64 local20 = 247

		                if (snapshotType == local20)
		                      = this.
		                      = this.

		                    this.CopyBuffer<ProjectM.Network.Snapshot_BloodHuntBuffer>()
		                else
		                    System.Int64 local22 = 249

		                    if (snapshotType != local22)
                                goto INSN_1814107D0
                            endif
		                endif
                        
		                  = this.
		                  = this.

		                this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		                  = this.
		                  = this.

		                this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		            else
		                System.Int64 local25 = 168

		                if (snapshotType != local25)

		                    if (snapshotType != local25)

		                        if (snapshotType == local25)
                                    goto INSN_1814107D0
                                endif

		                        if (snapshotType != local25)

		                            if (snapshotType != 1)

		                                if (snapshotType == local13)
		                                      = this.
		                                      = this.

		                                    this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		                                else
		                                      = this.
		                                      = this.

		                                    this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		                                      = this.
		                                      = this.

		                                    this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		                                      = this.
		                                      = this.

		                                    this.CopyBuffer<ProjectM.Network.Snapshot_InventoryBuffer>()
		                                      = this.
		                                      = this.

		                                    this.CopyBuffer<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer>()
		                                else
		                                    System.Int64 local31 = 151

		                                    if (snapshotType > local31)

		                                        if (snapshotType == local31)
                                                    goto INSN_18140FC56
                                                endif

		                                        if (snapshotType == local31)
                                                    goto INSN_1814107D0
                                                endif

		                                        if (snapshotType != local31)

		                                            if (snapshotType == local31)
                                                        goto INSN_1814107D0
                                                    endif

		                                            if (snapshotType == 1)
                                                        goto INSN_18140FA3B
                                                    endif
		                                            System.Int64 local32 = 162

		                                            if (snapshotType != local32)

		                                                if (snapshotType == local12)
		                                                      = this.
		                                                      = this.

		                                                    this.CopyBuffer<ProjectM.Network.Snapshot_AbilityStateBuffer>()
		                                                else
		                                                    System.Int64 local34 = 145

		                                                    if (snapshotType != local34)
		                                                        System.Int64 local35 = 149

		                                                        if (snapshotType != local35)

		                                                            if (snapshotType == local31)
		                                                            endif
                                                                    
		                                                              = this.
		                                                              = this.

		                                                            this.CopyBuffer<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>()
		                                                        else

		                                                            if (snapshotType > 30)

		                                                                if (snapshotType > 65)

		                                                                    if (local11 <= 39)
		                                                                        this += constant66
		                                                                          = this.
		                                                                          = this.

		                                                                        this.CopyBuffer<ProjectM.Network.Snapshot_ActiveServantMission>()
		                                                                          = this.
		                                                                          = this.

		                                                                        this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		                                                                          = this.
		                                                                          = this.

		                                                                        this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		                                                                          = this.
		                                                                          = this.

		                                                                        this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		                                                                          = this.
		                                                                          = this.

		                                                                        this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		                                                                          = this.
		                                                                          = this.

		                                                                        this.CopyBuffer<ProjectM.Network.Snapshot_InventoryBuffer>()
		                                                                          = this.
		                                                                          = this.

		                                                                        this.CopyBuffer<ProjectM.Network.Snapshot_Restricted_InventoryBuffer>()
		                                                                          = this.
		                                                                          = this.

		                                                                        this.CopyBuffer<ProjectM.Network.Snapshot_Script_BloodKey_SenseCastle_Entry>()
		                                                                          = this.
		                                                                          = this.

		                                                                        this.CopyBuffer<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>()
		                                                                          = this.
		                                                                          = this.

		                                                                        this.CopyBuffer<ProjectM.Network.Snapshot_InventoryBuffer>()
		                                                                          = this.
		                                                                          = this.

		                                                                        this.CopyBuffer<ProjectM.Network.Snapshot_PerksBuffer>()
		                                                                    else

		                                                                        if (local11 <= 12)
		                                                                            this += constant66
		                                                                              = this.
		                                                                              = this.

		                                                                            this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		                                                                              = this.
		                                                                              = this.

		                                                                            this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		                                                                              = this.
		                                                                              = this.

		                                                                            this.CopyBuffer<ProjectM.Network.Snapshot_InventoryBuffer>()
		                                                                              = this.
		                                                                              = this.

		                                                                            this.CopyBuffer<ProjectM.Network.Snapshot_RefinementstationRecipesBuffer>()
		                                                                              = this.
		                                                                              = this.

		                                                                            this.CopyBuffer<ProjectM.Network.Snapshot_SpawnedUnitsBuffer>()
		                                                                              = this.
		                                                                              = this.

		                                                                            this.CopyBuffer<ProjectM.Network.Snapshot_AchievementInProgressElement>()
		                                                                        else

		                                                                            if (snapshotType <= 6)
		                                                                                ProjectM.Network.NetworkSnapshotType local54 = snapshotType.Type
		                                                                                this += constant66
		                                                                            endif
                                                                                    

		                                                                            if (snapshotType <= 22)
		                                                                                ProjectM.Network.NetworkSnapshotType local55 = snapshotType.Type
		                                                                                local55 += constant88
		                                                                                  = this.
		                                                                                  = this.

		                                                                                this.CopyBuffer<ProjectM.Network.Snapshot_ProgressionBookBlueprintElement>()
		                                                                                  = this.
		                                                                                  = this.

		                                                                                this.CopyBuffer<ProjectM.Network.Snapshot_ProgressionBookRecipeElement>()
		                                                                                  = this.
		                                                                                  = this.

		                                                                                this.CopyBuffer<ProjectM.Network.Snapshot_ProgressionBookShapeshiftElement>()
		                                                                                  = this.
		                                                                                  = this.

		                                                                                this.CopyBuffer<ProjectM.Network.Snapshot_ProgressionBookTechElement>()
		                                                                                  = this.
		                                                                                  = this.

		                                                                                this.CopyBuffer<ProjectM.Network.Snapshot_AbilityGroupSlotBuffer>()
		                                                                                  = this.
		                                                                                  = this.

		                                                                                this.CopyBuffer<ProjectM.Network.Snapshot_AllyPermission>()
		                                                                                  = this.
		                                                                                  = this.

		                                                                                this.CopyBuffer<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction>()
		                                                                                  = this.
		                                                                                  = this.

		                                                                                this.CopyBuffer<ProjectM.Network.Snapshot_RespawnPointOwnerBuffer>()
		                                                                                  = this.
		                                                                                  = this.

		                                                                                this.CopyBuffer<ProjectM.Network.Snapshot_UnlockedWaypointElement>()
		                                                                                  = this.
		                                                                                  = this.

		                                                                                this.CopyBuffer<ProjectM.Network.Snapshot_UserMapZoneElement>()
		                                                                            else

		                                                                                if (snapshotType != 64)

		                                                                                    if (snapshotType == 65)
		                                                                                    endif
                                                                                            

		                                                                                    if (snapshotType > 14)

		                                                                                        if (snapshotType != 17)

		                                                                                            if (snapshotType != 21)

		                                                                                                if (snapshotType > 6)
                                                                                                            goto INSN_1814107D0
                                                                                                        endif
		                                                                                                snapshotType += constant105
		                                                                                            endif
                                                                                                    
		                                                                                              = this.
		                                                                                              = this.

		                                                                                            this.CopyBuffer<ProjectM.Network.Snapshot_InventoryBuffer>()
		                                                                                              = this.
		                                                                                              = this.

		                                                                                            this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		                                                                                              = this.
		                                                                                              = this.

		                                                                                            this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		                                                                                              = this.
		                                                                                              = this.

		                                                                                            this.CopyBuffer<ProjectM.Network.Snapshot_InventoryBuffer>()
		                                                                                              = this.
		                                                                                              = this.

		                                                                                            this.CopyBuffer<ProjectM.Network.Snapshot_ResearchBuffer>()
		                                                                                        else

		                                                                                            if (this != 0)

		                                                                                                if (this != 0)

		                                                                                                    if (this == 0)
                                                                                                                goto INSN_1814107D0
                                                                                                            endif

		                                                                                                    if (this == 0)
                                                                                                                goto INSN_1814107D0
                                                                                                            endif

		                                                                                                    if (this == 1)
                                                                                                                goto INSN_18140FC56
                                                                                                            endif

		                                                                                                    if (local11 > 6)
                                                                                                                goto INSN_1814107D0
                                                                                                            endif
		                                                                                                    local11 += constant114
		                                                                                                      = this.
		                                                                                                      = this.

		                                                                                                    this.CopyBuffer<ProjectM.Network.Snapshot_TeamAllies>()
		                                                                                                else
		                                                                                                      = this.
		                                                                                                      = this.

		                                                                                                    this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachedChildrenBuffer>()
		                                                                                                      = this.
		                                                                                                      = this.

		                                                                                                    this.CopyBuffer<ProjectM.Network.Snapshot_CastleBuildingAttachToParentsBuffer>()
		                                                                                                      = this.
		                                                                                                      = this.

		                                                                                                    this.CopyBuffer<ProjectM.Network.Snapshot_InventoryBuffer>()
		                                                                                                      = this.
		                                                                                                      = this.

		                                                                                                    this.CopyBuffer<ProjectM.Network.Snapshot_QueuedWorkstationCraftAction>()
		                                                                                                endif
                                                                                                        
		                                                                                                return
		                                                                                                 += sourceEntity
		                                                                                                this += snapshotType
		                                                                                                 += CopyBuffer
		                                                                                                snapshotType += CopyBuffer
		                                                                                                 += 65
		                                                                                                this += sourceEntity


