Type: UpdatePavementBonusJob


	Generated Pseudocode:

	Declaring Type: ProjectM.PavementBonusSystem/UpdatePavementBonusJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		System.Boolean boolean = .ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		if (boolean != False)

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.TranslationType

		    Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .GetNativeArray<Unity.Transforms.Translation>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.PavementBonus> pavementBonusType = this.PavementBonusType

		    Unity.Collections.NativeArray`1<ProjectM.PavementBonus> nativeArray3 = .GetNativeArray<ProjectM.PavementBonus>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Movement> movementType = this.MovementType

		    Unity.Collections.NativeArray`1<ProjectM.Movement> nativeArray4 = .GetNativeArray<ProjectM.Movement>()
		    Unity.Entities.BufferTypeHandle`1<ProjectM.FloatModificationBuffer> floatModificationBufferType = this.FloatModificationBufferType

		    Unity.Entities.BufferAccessor`1<ProjectM.FloatModificationBuffer> bufferAccessor = .GetBufferAccessor<ProjectM.FloatModificationBuffer>()
		    ulong local18 = 0

		    System.Int32 count = chunk.Count

		    if (count > 0)

		        Unity.Transforms.Translation elementAsReadonlyRef = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Unity.Transforms.Translation>()

		        ProjectM.PavementBonus elementAsReadonlyRef2 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Unity.Transforms.Translation>()

		        ProjectM.Movement elementAsReadonlyRef3 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Unity.Transforms.Translation>()

		        if (elementAsReadonlyRef2.ModificationId == 0)

		            Unity.Entities.DynamicBuffer`1<T> item = .Item
		            ulong local32 = 0
		            System.Int32 5 = 5

		            ProjectM.ModificationId modificationId = elementAsReadonlyRef3.ApplyModification()
		            elementAsReadonlyRef2.ModificationId = modificationId
		        else
		            ulong local37 = 0
		        endif
                
		          = elementAsReadonlyRef.

		        Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		          = this.
		        Unity.Entities.LookupCache m_Cache = this.SpatialLookupParams.DestroyType.m_Cache

		        System.Boolean boolean2 = ProjectM.CastleBuilding.RoomUtility.TryGetSpeedBonusAtTile()

		        if (boolean2 != False)
                    goto INSN_18069CC33
                endif

		        if (boolean2 == False)
                    goto INSN_18069CC31
                endif

		        INSN_18069CC31:
		        elementAsReadonlyRef2.MovementSpeed = local37

		        INSN_18069CC33:
		        ulong local58 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean2 == False)
                    goto INSN_18069CCA3
                endif

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 == False)
                    goto INSN_18069CCA3
                endif

		        ProjectM.PavementBonusSource item2 = .Item

		        if (boolean3 == False)
                    goto INSN_18069CC9D
                endif

		        INSN_18069CC9D:
		        elementAsReadonlyRef2.MovementSpeed = m_Cache

		        INSN_18069CCA3:

		        if (boolean3 == False)
                    goto INSN_18069CCB1
                endif
		        System.Int64 local63 = 1

		        INSN_18069CCB1:

		        if (local63 == 0)
                    goto INSN_18069CD06
                endif
		        System.Int32 modificationId2 = elementAsReadonlyRef2.ModificationId
		        ulong local65 = 0

		        [instruction error - managed method being called is null]
		        System.Single local66 = item2.MovementSpeed

		        Unity.Entities.DynamicBuffer`1<T> item3 = modificationId2.Item

		        System.Boolean boolean4 = elementAsReadonlyRef3.ModifyModification()

		        INSN_18069CD06:
		        local18 += 1

		        System.Int32 count2 = elementAsReadonlyRef3.Count
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()


