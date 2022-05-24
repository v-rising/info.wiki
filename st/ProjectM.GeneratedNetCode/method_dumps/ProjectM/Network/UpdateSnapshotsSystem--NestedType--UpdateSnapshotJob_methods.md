Type: UpdateSnapshotJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_1_Translation(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<Unity.Transforms.Translation>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Translation>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local28 == False)
                goto INSN_1803D8266
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803D8266:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_2_Rotation(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<Unity.Transforms.Rotation>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Rotation>()
		    snapshotPointer. = constant28

		    [instruction error - managed method being called is null]
		    System.Boolean local28 = snapshotPointer == 0

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local28 == False)
                goto INSN_1803D9F7C
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803D9F7C:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_3_YieldResourcesOnSalvage(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.YieldResourcesOnSalvage>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_YieldResourcesOnSalvage>()
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype
		    elementPointer2.m_value = constant30

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = constant30 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local28 = constant30 == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local28 == False)
                goto INSN_1803DC7F4
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DC7F4:
		      = .
		    snapshotPointer. = currentFrame

		    if (local28 == False)
                goto INSN_1803DC829
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803DC829:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_4_Vision(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Vision>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Vision>()
		      = .
		    snapshotPointer. = snapshotPointer
		      = .
		    elementPointer2. = snapshotPointer

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    System.Boolean boolean2 = elementPointer2.Equals()
		    System.Boolean local32 = boolean2 == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local32 == False)
                goto INSN_1803DE975
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DE975:
		      = .
		    snapshotPointer. = currentFrame

		    if (local32 == False)
                goto INSN_1803DE9A5
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803DE9A5:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_5_Velocity(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Velocity>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Velocity>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local28 == False)
                goto INSN_1803E1456
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803E1456:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_6_VBloodConsumeSource(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.VBloodConsumeSource>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_VBloodConsumeSource>()
		    System.Int32 0 = 0
		    snapshotPointer. = constant30

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local26 == False)
                goto INSN_1803E32F6
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803E32F6:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_7_VBloodBoundMapIcon(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.VBloodBoundMapIcon>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_VBloodBoundMapIcon>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local26 == False)
                goto INSN_1803E52C9
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803E52C9:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_8_VBloodAbilityReplaceBuff(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.VBloodAbilityReplaceBuff>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_VBloodAbilityReplaceBuff>()
		    ulong local21 = 0
		    snapshotPointer. = local5
		    snapshotPointer. = local5

		    [instruction error - managed method being called is null]
		      = .
		    System.Boolean local26 = snapshotPointer == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local28 = snapshotPointer == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local28 == False)
                goto INSN_1803E71C8
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E71C8:
		      = .
		    snapshotPointer. = currentFrame

		    if (local28 == False)
                goto INSN_1803E71F7
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803E71F7:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_9_WaypointMapIcon(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.WaypointMapIcon>()

		System.Int32 count = chunk.Count
		ulong local11 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_WaypointMapIcon>()
		      = .
		    System.Int32 0 = 0
		    snapshotPointer. = constant29
		      = .
		    elementPointer2.m_value = constant29

		    System.Boolean boolean = ProjectM.Network.SyncNetworkId.Equals()
		    System.Boolean local28 = boolean == False

		    System.Boolean boolean2 = elementPointer2.Equals(elementPointer2) //(Byte obj)
		    System.Boolean local31 = boolean2 == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local31 == False)
                goto INSN_1803E9587
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E9587:
		      = .
		    snapshotPointer. = currentFrame

		    if (local31 == False)
                goto INSN_1803E95B6
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803E95B6:
		    local11 += 1
		    local11 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_10_Wallpaper_TwoSplits(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Wallpaper_TwoSplits>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Wallpaper_TwoSplits>()
		    System.Int32 0 = 0
		    snapshotPointer. = constant30
		      = .
		    elementPointer2.m_value = constant30

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = constant30 == 0

		    System.Boolean boolean = elementPointer2.Equals()
		    System.Boolean local29 = boolean == False

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local29 == False)
                goto INSN_1803C4669
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803C4669:
		      = .
		    snapshotPointer. = currentFrame

		    if (local29 == False)
                goto INSN_1803C469E
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803C469E:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_11_Wallpaper_NotSplit(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Wallpaper_NotSplit>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Wallpaper_NotSplit>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local26 == False)
                goto INSN_1803C61DB
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C61DB:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_12_Wallpaper_FourSplits(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)

		if (constant1 == 0)
		endif
        
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Wallpaper_FourSplits>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count <= 0)
            goto INSN_1803C80DD
        endif

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Wallpaper_FourSplits>()
		System.Int32 0 = 0
		snapshotPointer. = componentArrayFromIndexInArchetype
		local10.m_value = componentArrayFromIndexInArchetype
		snapshotPointer. = componentArrayFromIndexInArchetype
		snapshotPointer. = componentArrayFromIndexInArchetype

		[instruction error - managed method being called is null]
		System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		[instruction error - managed method being called is null]
		System.Boolean local28 = componentArrayFromIndexInArchetype == 0

		[instruction error - managed method being called is null]
		System.Boolean local30 = componentArrayFromIndexInArchetype == 0

		[instruction error - managed method being called is null]
		System.Boolean local32 = componentArrayFromIndexInArchetype == 0

		if (constant35 != 0)
            goto INSN_1803C802E
        endif

		INSN_1803C802E:
		snapshotPointer. = constant39

		if (constant38 == 0)
            goto INSN_1803C8048
        endif
		System.Int32 currentFrame = this.CurrentFrame

		INSN_1803C8048:
		  = .
		snapshotPointer. = currentFrame

		if (local30 == False)
            goto INSN_1803C805B
        endif
		System.Int32 currentFrame2 = this.CurrentFrame

		INSN_1803C805B:
		  = .
		snapshotPointer. = currentFrame2

		if (local32 == False)
            goto INSN_1803C806D
        endif
		System.Int32 currentFrame3 = this.CurrentFrame

		INSN_1803C806D:
		  = .
		snapshotPointer. = currentFrame3

		if (local32 == False)
            goto INSN_1803C80A7
        endif
		System.Int32 currentFrame4 = this.CurrentFrame
		elementPointer2.m_value = currentFrame4
		currentFrame3.m_value = currentFrame4

		INSN_1803C80A7:
		local10 += 1
		local10 += 1
		 += 10

		INSN_1803C80DD:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_13_UserTeam(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.UserTeam>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_UserTeam>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803CA829
            endif

		    INSN_1803CA829:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803CA85B
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803CA85B:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_14_UserOwner(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.UserOwner>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_UserOwner>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803CCA79
            endif

		    INSN_1803CCA79:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803CCAAB
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803CCAAB:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_16_UserHealth(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.UserHealth>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_UserHealth>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = local10
		    elementPointer.m_value = constant29
		      = .
		    input.SnapshotArchetypeSize = constant29

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local27 = boolean == False

		    System.Boolean boolean2 = elementPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    System.Boolean boolean3 = input.Equals()
		    System.Boolean local33 = boolean3 == False

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant35

		    if (local30 == False)
                goto INSN_1803D0D2A
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D0D2A:
		      = .
		    snapshotPointer. = currentFrame

		    if (local33 == False)
                goto INSN_1803D0D3D
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D0D3D:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local33 == False)
                goto INSN_1803D0D74
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803D0D74:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_19_UnitStats(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> local4 = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> local5 = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* local6 = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.UnitStats>()
		ulong local7 = 0

		System.Int32 local8 = chunk.Count
		ulong local9 = 0

		if (local8 > 0)

		    Unity.Entities.DynamicBuffer`1<T> local10 = chunk.Item
		    ulong local11 = 0

		    System.Byte* local12 = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> local13 = .Item
		    ulong local14 = 0

		    System.Byte* local15 = Unity.Entities.BufferHeader.GetElementPointer()
		    ulong local16 = 0
		    System.Int32 local17 = input.ComponentPositionInSnapshot

		    T* local19 = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_UnitStats>()
		    ulong local20 = 0
		    System.Int32 local21 = input.FrameChangedArchetypeSize
		    System.Int32 local22 = input.ComponentFieldsFrameChangedIndex
		    System.Int64 local24 = 3
		      = local21.
		    local15. = constant24
		      = local21.
		    local15. = 
		      = local21.
		    local15. = constant24
		      = local21.
		    local15. = 
		      = local21.
		    local15. = constant24
		      = local21.
		    local15. = 
		      = local21.
		    local15. = constant24
		    local15. = 

		    if (local8 == 0)
		          = local21.
		        local15.m_value = constant25
		          = local21.
		        local15. = 
		          = local21.
		        local15. = constant25
		          = local21.
		        local15. = 
		          = local21.
		          = local21.
		        local15. = constant25
		        local15. = 
		        local15. = local21
		        System.Int64 local25 = local9 * 488
		        local25 += local6
		        System.Int64 local26 = local9 * 488
		        local26 += local6
		          = local26.
		        local21. = local9
		          = local26.
		        local9. = local9
		          = local26.
		        input.TypeIndexInArchetype = local9
		          = local26.
		        local9. = local9
		          = local26.
		        chunkAccessors. = local9
		          = local26.
		        local6. = local9
		          = local26.
		        local15. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9
		        ulong local27 = 0
		          = local26.
		        local21. = local9
		          = local26.
		        local21. = local9

		        System.Boolean local28 = local21.Equals()
		        System.Boolean local29 = local28 == False
		        ulong local30 = 0

		        System.Boolean local31 = local9.Equals()
		        System.Boolean local32 = local31 == False
		        ulong local33 = 0

		        System.Boolean local34 = input.Equals()
		        System.Boolean local35 = local34 == False
		        ulong local36 = 0

		        System.Boolean local37 = local9.Equals()
		        System.Boolean local38 = local37 == False
		        ulong local39 = 0

		        System.Boolean local40 = chunkAccessors.Equals()
		        System.Boolean local41 = local40 == False
		        ulong local42 = 0

		        System.Boolean local43 = local6.Equals()
		        System.Boolean local44 = local43 == False
		        ulong local45 = 0

		        System.Boolean local46 = local15.Equals()
		        System.Boolean local47 = local46 == False
		        ulong local48 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_20_UnitSpawnHandler(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.UnitSpawnHandler>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_UnitSpawnHandler>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803D84F9
            endif

		    INSN_1803D84F9:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803D852B
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803D852B:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_21_UnitSpawnerstation(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.UnitSpawnerstation>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_UnitSpawnerstation>()
		      = .
		    System.Int64 local25 = local10 * 52
		      = .
		    snapshotPointer. = local10
		    elementPointer.m_value = constant28
		      = .
		    input.SnapshotArchetypeSize = snapshotPointer

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = snapshotPointer == 0

		    System.Boolean boolean = elementPointer.Equals()
		    System.Boolean local30 = boolean == False

		    System.Boolean boolean2 = input.Equals()
		    System.Boolean local33 = boolean2 == False

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local30 == False)
                goto INSN_1803D87E5
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D87E5:
		      = .
		    snapshotPointer. = currentFrame

		    if (local33 == False)
                goto INSN_1803D87F8
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D87F8:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local33 == False)
                goto INSN_1803D882F
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803D882F:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_22_UnitLevel(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.UnitLevel>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_UnitLevel>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local26 == False)
                goto INSN_1803D8A89
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803D8A89:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_23_TravelToTargetRadius(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.TravelToTargetRadius>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_TravelToTargetRadius>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local28 == False)
                goto INSN_1803D8CDD
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803D8CDD:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_24_TravelToTarget(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.TravelToTarget>()

		System.Int32 count = chunk.Count
		ulong local11 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_TravelToTarget>()
		      = .
		    System.Int64 local27 = local11 * 124
		      = chunk.
		    ulong local28 = 0
		    snapshotPointer. = local11
		    input.SnapshotArchetypeSize = local28

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        input.SnapshotArchetypeSize = item3
		    endif
            

		    System.Boolean boolean2 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local33 = boolean2 == False

		    System.Boolean boolean3 = input.Equals()
		    System.Boolean local36 = boolean3 == False

		    if (local33 != False)
                goto INSN_1803D8FAE
            endif

		    INSN_1803D8FAE:
		    snapshotPointer. = constant45

		    if (local36 == False)
                goto INSN_1803D8FBE
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D8FBE:
		      = .
		    snapshotPointer. = currentFrame

		    if (local36 == False)
                goto INSN_1803D8FF0
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803D8FF0:
		    local11 += 1
		    local11 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_25_TravelBuff(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.TravelBuff>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_TravelBuff>()
		      = .
		    snapshotPointer. = local10
		      = .
		    snapshotPointer. = local10

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local29 = boolean == False

		    System.Boolean boolean2 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local32 = boolean2 == False

		    if (local29 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local32 == False)
                goto INSN_1803D92A9
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D92A9:
		      = .
		    snapshotPointer. = currentFrame

		    if (local32 == False)
                goto INSN_1803D92E1
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803D92E1:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_26_Torture(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Torture>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Torture>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local28 == False)
                goto INSN_1803D952C
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803D952C:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_27_TimeScale(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.TimeScale>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_TimeScale>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local28 == False)
                goto INSN_1803D978D
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803D978D:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_28_TileModel(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Tiles.TileModel>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_TileModel>()
		    local5 += componentArrayFromIndexInArchetype
		    snapshotPointer. = local5

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local26 == False)
                goto INSN_1803D99EC
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803D99EC:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_29_TeleportBuff(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.TeleportBuff>()

		System.Int32 count = chunk.Count
		ulong local11 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_TeleportBuff>()
		      = .
		      = .
		    snapshotPointer. = local11
		      = .
		    elementPointer. = snapshotPointer
		    input.SnapshotArchetypeSize = constant28

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local29 = boolean == False

		    System.Boolean boolean2 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local32 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local34 = boolean2 == False

		    if (local29 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local32 == False)
                goto INSN_1803D9CAE
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D9CAE:
		      = .
		    snapshotPointer. = currentFrame

		    if (local34 == False)
                goto INSN_1803D9CC1
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D9CC1:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local34 == False)
                goto INSN_1803D9CF8
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803D9CF8:
		    local11 += 1
		    local11 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_31_Team(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Team>()
		ulong local9 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Team>()
		    ulong local25 = 0
		    System.Int64 local26 = local9 * 28
		    snapshotPointer. = local25
		      = .

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)
		          = .

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local31 = boolean2 == False

		    if (local31 != False)
                goto INSN_1803DA534
            endif

		    INSN_1803DA534:
		    snapshotPointer. = constant42

		    if (local31 == False)
                goto INSN_1803DA564
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803DA564:
		    local9 += 1
		    local9 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_32_TargetDirection(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.TargetDirection>()

		System.Int32 count = chunk.Count
		ulong local11 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_TargetDirection>()
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = snapshotPointer
		    elementPointer.m_value = snapshotPointer
		    local11.m_value = snapshotPointer
		    input.TypeIndexInArchetype = snapshotPointer
		    elementPointer2.m_value = snapshotPointer

		    System.Boolean boolean = ProjectM.Network.SyncDirection3D.Equals()
		    System.Boolean local29 = boolean == False

		    System.Boolean boolean2 = elementPointer.Equals(local5) //(ModifiableBool other)
		    System.Boolean local32 = boolean2 == False

		    System.Boolean boolean3 = local11.Equals(local5) //(Single obj)
		    System.Boolean local35 = boolean3 == False

		    System.Boolean boolean4 = ProjectM.Network.SyncDirection3D.Equals()
		    System.Boolean local38 = boolean4 == False

		    System.Boolean boolean5 = elementPointer2.Equals(local5) //(ModifiableBool other)
		    System.Boolean local41 = boolean5 == False

		    System.Boolean boolean6 = elementPointer2.Equals()
		    System.Boolean local44 = boolean6 == False

		    if (snapshotPointer == 0)
		    endif
            
		    snapshotPointer. = constant40

		    if (constant42 == 0)
                goto INSN_1803DA8E8
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DA8E8:
		      = .
		    snapshotPointer. = currentFrame

		    if (local35 == False)
                goto INSN_1803DA8FB
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803DA8FB:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local38 == False)
                goto INSN_1803DA90F
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803DA90F:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local41 == False)
                goto INSN_1803DA923
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803DA923:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local44 == False)
                goto INSN_1803DA936
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame

		    INSN_1803DA936:
		      = .
		    snapshotPointer. = currentFrame5

		    if (local44 == False)
                goto INSN_1803DA976
            endif
		    System.Int32 currentFrame6 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame6
		    currentFrame5.m_value = currentFrame6

		    INSN_1803DA976:
		    local11 += 1
		    local11 += 1
		     += 80
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_33_TargetAoE(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.TargetAoE>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_TargetAoE>()
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype
		      = .
		    elementPointer2. = componentArrayFromIndexInArchetype

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local29 = boolean == False

		    System.Boolean boolean2 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local32 = boolean2 == False

		    if (local29 == False)
		    endif
            
		    snapshotPointer. = constant35

		    if (local32 == False)
                goto INSN_1803DAC3C
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DAC3C:
		      = .
		    snapshotPointer. = currentFrame

		    if (local32 == False)
                goto INSN_1803DAC6C
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803DAC6C:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_34_TakeDamageInSun(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.TakeDamageInSun>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_TakeDamageInSun>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = local10
		    elementPointer2.m_value = constant29

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local27 = boolean == False

		    System.Boolean boolean2 = elementPointer2.Equals(elementPointer2) //(Byte obj)
		    System.Boolean local30 = boolean2 == False

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local30 == False)
                goto INSN_1803DAEEC
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DAEEC:
		      = .
		    snapshotPointer. = currentFrame

		    if (local30 == False)
                goto INSN_1803DAF18
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803DAF18:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_35_SyncedServerDebugSettings(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.SyncedServerDebugSettings>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_SyncedServerDebugSettings>()
		      = .
		      = .
		    System.Int64 local25 = local10 * 35
		    local25 += componentArrayFromIndexInArchetype
		    System.Int64 local27 = local10 * 35
		    local27 += componentArrayFromIndexInArchetype
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    local10.m_value = local10
		      = local27.
		    input.SnapshotArchetypeSize = local10
		      = local27.
		    elementPointer2.m_value = local10
		      = local27.
		    local10.m_value = local10
		      = local27.
		    componentArrayFromIndexInArchetype. = local10
		      = local27.
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		      = local27.
		    snapshotPointer. = local10
		    snapshotPointer. = constant30
		      = local27.
		    snapshotPointer. = constant30
		      = local27.
		    snapshotPointer. = constant30
		      = local27.
		    snapshotPointer. = constant30
		      = local27.
		    snapshotPointer. = constant30
		      = local27.
		    snapshotPointer. = constant30

		    [instruction error - managed method being called is null]
		    System.Boolean local29 = constant30 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local31 = constant30 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local33 = constant30 == 0

		    System.Boolean boolean = elementPointer2.Equals()
		    System.Boolean local36 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local38 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local40 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local42 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local44 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local46 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local48 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local50 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local52 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local54 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local56 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local58 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local60 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local62 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local64 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local66 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local68 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local70 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local72 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local74 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local76 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local78 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local80 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local82 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local84 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local86 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local88 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local90 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local92 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local94 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local96 = boolean == False

		    if (constant73 == 0)
		    endif
            
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB62E
            endif

		    INSN_1803DB62E:
		      = .
		    snapshotPointer. = constant77

		    if (local33 == False)
                goto INSN_1803DB641
            endif

		    INSN_1803DB641:
		      = .
		    snapshotPointer. = constant77

		    if (local36 == False)
                goto INSN_1803DB654
            endif

		    INSN_1803DB654:
		      = .
		    snapshotPointer. = constant77

		    if (local38 == False)
                goto INSN_1803DB667
            endif

		    INSN_1803DB667:
		      = .
		    snapshotPointer. = constant77

		    if (local40 == False)
                goto INSN_1803DB67A
            endif

		    INSN_1803DB67A:
		      = .
		    snapshotPointer. = constant77

		    if (local42 == False)
                goto INSN_1803DB68D
            endif

		    INSN_1803DB68D:
		      = .
		    snapshotPointer. = constant77

		    if (constant83 == 0)
                goto INSN_1803DB6A6
            endif

		    INSN_1803DB6A6:
		      = .
		    snapshotPointer. = constant77

		    if (constant85 == 0)
                goto INSN_1803DB6BF
            endif

		    INSN_1803DB6BF:
		      = .
		    snapshotPointer. = constant77

		    if (constant87 == 0)
                goto INSN_1803DB6D8
            endif

		    INSN_1803DB6D8:
		      = .
		    snapshotPointer. = constant77

		    if (constant89 == 0)
                goto INSN_1803DB6F1
            endif

		    INSN_1803DB6F1:
		      = .
		    snapshotPointer. = constant77

		    if (constant91 == 0)
                goto INSN_1803DB709
            endif

		    INSN_1803DB709:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB71E
            endif

		    INSN_1803DB71E:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB733
            endif

		    INSN_1803DB733:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB748
            endif

		    INSN_1803DB748:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB75D
            endif

		    INSN_1803DB75D:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB772
            endif

		    INSN_1803DB772:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB787
            endif

		    INSN_1803DB787:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB79C
            endif

		    INSN_1803DB79C:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB7B1
            endif

		    INSN_1803DB7B1:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB7C6
            endif

		    INSN_1803DB7C6:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB7DB
            endif

		    INSN_1803DB7DB:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB7F0
            endif

		    INSN_1803DB7F0:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB805
            endif

		    INSN_1803DB805:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB81A
            endif

		    INSN_1803DB81A:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB82F
            endif

		    INSN_1803DB82F:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB844
            endif

		    INSN_1803DB844:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB859
            endif

		    INSN_1803DB859:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB86E
            endif

		    INSN_1803DB86E:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB883
            endif

		    INSN_1803DB883:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB898
            endif

		    INSN_1803DB898:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB8AD
            endif

		    INSN_1803DB8AD:
		      = .
		    snapshotPointer. = constant77

		    if ( == 0)
                goto INSN_1803DB8C5
            endif

		    INSN_1803DB8C5:
		      = .
		    snapshotPointer. = constant77

		    if (local96 == False)
                goto INSN_1803DB8DD
            endif

		    INSN_1803DB8DD:
		      = .
		    snapshotPointer. = constant77

		    if (local96 == False)
                goto INSN_1803DB997
            endif
		    elementPointer2.m_value = local96

		    INSN_1803DB997:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_36_StoredBlood(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.StoredBlood>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_StoredBlood>()
		    ulong local21 = 0
		    snapshotPointer. = local10
		    componentArrayFromIndexInArchetype. = local21

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local30 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local30 == False)
                goto INSN_1803DBC2D
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DBC2D:
		      = .
		    snapshotPointer. = currentFrame

		    if (local30 == False)
                goto INSN_1803DBC5B
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803DBC5B:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_37_Stealthable(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Stealthable>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Stealthable>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype
		      = .
		    input.SnapshotArchetypeSize = componentArrayFromIndexInArchetype
		      = .
		    elementPointer2. = componentArrayFromIndexInArchetype

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    System.Boolean boolean2 = input.Equals()
		    System.Boolean local31 = boolean2 == False

		    System.Boolean boolean3 = elementPointer2.Equals()
		    System.Boolean local34 = boolean3 == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant35

		    if (local31 == False)
                goto INSN_1803DBF3F
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DBF3F:
		      = .
		    snapshotPointer. = currentFrame

		    if (local34 == False)
                goto INSN_1803DBF52
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803DBF52:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local34 == False)
                goto INSN_1803DBF8A
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803DBF8A:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_38_StationServants(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.StationServants>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_StationServants>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local5

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local26 == False)
                goto INSN_1803DC1EB
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803DC1EB:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_39_StaticTransformCompatible(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.StaticTransformCompatible>()
		ulong local9 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_StaticTransformCompatible>()
		      = .
		    System.Int32 0 = 0
		    snapshotPointer. = constant26
		      = .
		      = .
		    elementPointer.m_value = constant23
		    elementPointer. = 
		      = .
		    snapshotPointer. = snapshotPointer
		      = .
		    local6.m_value = constant23
		      = .
		    snapshotPointer. = snapshotPointer

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local30 = boolean == False
		      = .

		    [instruction error - managed method being called is null]
		    System.Boolean local32 = local5 == 0

		    System.Boolean boolean2 = local6.Equals(local5) //(StaticTransformIndex other)
		    System.Boolean local35 = boolean2 == False
		    ulong local36 = 0

		    [instruction error - managed method being called is null]
		    System.Boolean local37 = boolean2 == False

		    if (local5 == 0)
		    endif
            
		    snapshotPointer. = constant35

		    if (local36 == 0)
                goto INSN_1803DC4FE
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DC4FE:
		      = .
		    snapshotPointer. = currentFrame

		    if (local32 == False)
                goto INSN_1803DC513
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803DC513:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local35 == False)
                goto INSN_1803DC529
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803DC529:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local37 == False)
                goto INSN_1803DC53E
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803DC53E:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local37 == False)
                goto INSN_1803DC575
            endif
		      = .
		    System.Int32 currentFrame5 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame5
		      = .
		    currentFrame4.m_value = currentFrame5

		    INSN_1803DC575:
		    local6 += 1
		    local6 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_40_StartGraveyardMapIcon(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.StartGraveyardMapIcon>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_StartGraveyardMapIcon>()
		    ulong local21 = 0
		    snapshotPointer. = local5

		    System.Boolean boolean = ProjectM.Network.SyncNetworkId.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local28 == False)
                goto INSN_1803DCA8D
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803DCA8D:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_41_SpellTarget(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.SpellTarget>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_SpellTarget>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803DCD0A
            endif

		    INSN_1803DCD0A:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803DCD3C
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803DCD3C:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_42_SpellMovement(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.SpellMovement>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_SpellMovement>()
		    System.Int64 local26 = local10 * 68
		      = .
		    snapshotPointer. = local10
		      = .
		    snapshotPointer. = local10

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local30 = boolean == False

		    System.Boolean boolean2 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local33 = boolean2 == False

		    if (local30 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local33 == False)
                goto INSN_1803DCFF9
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DCFF9:
		      = .
		    snapshotPointer. = currentFrame

		    if (local33 == False)
                goto INSN_1803DD031
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803DD031:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_43_SpawnSleepingBuff(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.SpawnSleepingBuff>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_SpawnSleepingBuff>()
		      = .
		      = .
		    snapshotPointer. = local10
		      = .
		    elementPointer2.m_value = constant27

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local29 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local31 = boolean == False

		    if (local29 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local31 == False)
                goto INSN_1803DD2EC
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DD2EC:
		      = .
		    snapshotPointer. = currentFrame

		    if (local31 == False)
                goto INSN_1803DD31C
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803DD31C:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_45_Durability(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Shared.Durability>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Durability>()
		    System.Int64 local25 = local10 * 52
		    snapshotPointer. = constant29

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local29 = boolean == False

		    if (local29 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local29 == False)
                goto INSN_1803DD88C
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803DD88C:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_46_Shapeshift(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Shapeshift>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Shapeshift>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local27 = boolean == False

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local27 == False)
                goto INSN_1803DDAD9
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803DDAD9:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_47_ServerTime(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ServerTime>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ServerTime>()
		    System.Int32 0 = 0
		    snapshotPointer. = constant30

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local28 == False)
                goto INSN_1803DDD42
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803DDD42:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_48_ServerDebugViewData(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ServerDebugViewData>()
		ulong local7 = 0

		System.Int32 count = chunk.Count
		ulong local9 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ServerDebugViewData>()
		    System.Int32 frameChangedArchetypeSize = input.FrameChangedArchetypeSize
		    System.Int32 0 = 0
		      = frameChangedArchetypeSize.
		      = frameChangedArchetypeSize.
		      = frameChangedArchetypeSize.
		     += componentArrayFromIndexInArchetype
		      = count.
		    frameChangedArchetypeSize.m_value = snapshotPointer
		    elementPointer.m_value = constant25
		      = count.
		    local9.m_value = constant25
		      = count.
		    input.SnapshotArchetypeSize = constant25
		      = count.
		    elementPointer2.m_value = constant25
		      = count.
		    componentArrayFromIndexInArchetype. = constant25
		      = count.
		      = count.
		      = count.
		    frameChangedArchetypeSize. = constant25
		      = count.
		    frameChangedArchetypeSize. = constant25
		      = count.
		    frameChangedArchetypeSize. = constant25
		      = count.
		    frameChangedArchetypeSize. = constant25
		      = count.
		    frameChangedArchetypeSize. = constant25
		      = count.
		    frameChangedArchetypeSize. = constant25
		      = count.
		    frameChangedArchetypeSize. = constant25
		      = count.
		    frameChangedArchetypeSize. = constant25
		      = count.
		    frameChangedArchetypeSize. = constant25

		    System.Boolean boolean = frameChangedArchetypeSize.Equals()
		    System.Boolean local27 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local29 = boolean == False

		    System.Boolean boolean2 = local9.Equals()
		    System.Boolean local32 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local34 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local36 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local38 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local40 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local42 = boolean2 == False

		    System.Boolean boolean3 = componentArrayFromIndexInArchetype.Equals()
		    System.Boolean local45 = boolean3 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local47 = boolean3 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local49 = boolean3 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local51 = boolean3 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local53 = boolean3 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local55 = boolean3 == False

		    System.Boolean boolean4 = componentArrayFromIndexInArchetype.Equals()
		    System.Boolean local58 = boolean4 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local60 = boolean4 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local62 = boolean4 == False
		    System.Int32 128 = 128

		    if (constant50 == 0)
		    endif
            
		    componentArrayFromIndexInArchetype. = 128

		    if ( == 0)
                goto INSN_1803DE1E8
            endif
		      = local9.

		    INSN_1803DE1E8:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if (constant54 == 0)
                goto INSN_1803DE201
            endif
		      = local9.

		    INSN_1803DE201:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if (local34 == False)
                goto INSN_1803DE214
            endif
		      = local9.

		    INSN_1803DE214:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if (local36 == False)
                goto INSN_1803DE227
            endif
		      = local9.

		    INSN_1803DE227:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if (local38 == False)
                goto INSN_1803DE23A
            endif
		      = local9.

		    INSN_1803DE23A:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if (local40 == False)
                goto INSN_1803DE24D
            endif
		      = local9.

		    INSN_1803DE24D:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if (local42 == False)
                goto INSN_1803DE260
            endif
		      = local9.

		    INSN_1803DE260:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if (constant61 == 0)
                goto INSN_1803DE279
            endif
		      = local9.

		    INSN_1803DE279:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if (constant63 == 0)
                goto INSN_1803DE292
            endif
		      = local9.

		    INSN_1803DE292:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if (constant65 == 0)
                goto INSN_1803DE2A9
            endif
		      = local9.

		    INSN_1803DE2A9:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if ( == 0)
                goto INSN_1803DE2BE
            endif
		      = local9.

		    INSN_1803DE2BE:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if ( == 0)
                goto INSN_1803DE2D3
            endif
		      = local9.

		    INSN_1803DE2D3:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if ( == 0)
                goto INSN_1803DE2E8
            endif
		      = local9.

		    INSN_1803DE2E8:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if ( == 0)
                goto INSN_1803DE2FD
            endif
		      = local9.

		    INSN_1803DE2FD:
		      = .
		    componentArrayFromIndexInArchetype. = 128
		      = local9.
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if (local62 == False)
                goto INSN_1803DE323
            endif
		      = local9.

		    INSN_1803DE323:
		      = .
		    componentArrayFromIndexInArchetype. = 128

		    if (local62 == False)
                goto INSN_1803DE38A
            endif
		      = local9.
		    local62.m_value = componentArrayFromIndexInArchetype
		      = local36.

		    INSN_1803DE38A:
		    local9 += 1
		    local9 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_49_ServerDebugLogs(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ServerDebugLogs>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ServerDebugLogs>()
		    snapshotPointer. = snapshotPointer
		    input.SnapshotArchetypeSize = snapshotPointer
		    snapshotPointer. = snapshotPointer
		    snapshotPointer. = snapshotPointer

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = snapshotPointer == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local29 = snapshotPointer == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local31 = snapshotPointer == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local33 = snapshotPointer == 0

		    if (constant34 == 0)
		    endif
            
		    snapshotPointer. = constant35

		    if (constant37 == 0)
                goto INSN_1803DE66D
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DE66D:
		      = .
		    snapshotPointer. = currentFrame

		    if (local31 == False)
                goto INSN_1803DE680
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803DE680:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local33 == False)
                goto INSN_1803DE692
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803DE692:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local33 == False)
                goto INSN_1803DE6CC
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		    currentFrame3.m_value = currentFrame4

		    INSN_1803DE6CC:
		    local10 += 1
		    local10 += 1
		     += 16
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_50_ServantPower(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ServantPower>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ServantPower>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = local10
		      = .
		    elementPointer.m_value = componentArrayFromIndexInArchetype
		    input.SnapshotArchetypeSize = constant29

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = constant29 == 0

		    System.Boolean boolean = elementPointer.Equals()
		    System.Boolean local29 = boolean == False

		    System.Boolean boolean2 = input.Equals()
		    System.Boolean local32 = boolean2 == False

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant35

		    if (local29 == False)
                goto INSN_1803DEC58
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DEC58:
		      = .
		    snapshotPointer. = currentFrame

		    if (local32 == False)
                goto INSN_1803DEC6B
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803DEC6B:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local32 == False)
                goto INSN_1803DECA2
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803DECA2:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_51_ServantEquipment(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ServantEquipment>()
		ulong local7 = 0

		System.Int32 count = chunk.Count
		ulong local9 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ServantEquipment>()
		    ulong local24 = 0
		      = .
		      = .
		      = .
		    snapshotPointer. = local24
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		      = .
		    snapshotPointer. = boolean
		    ulong local28 = 0
		    snapshotPointer. = local28
		      = .

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1803DEF71
            endif
		      = .

		    ProjectM.Network.NetworkId item4 = .Item
		    snapshotPointer. = item4

		    INSN_1803DEF71:
		      = .
		    snapshotPointer. = item4
		    ulong local31 = 0
		    snapshotPointer. = local31
		      = .

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_1803DEFAE
            endif
		      = .

		    ProjectM.Network.NetworkId item5 = .Item
		    snapshotPointer. = item5

		    INSN_1803DEFAE:
		      = .
		    snapshotPointer. = item5
		    ulong local34 = 0
		    snapshotPointer. = local34
		      = .

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)
                goto INSN_1803DEFEB
            endif
		      = .

		    ProjectM.Network.NetworkId item6 = .Item
		    snapshotPointer. = item6

		    INSN_1803DEFEB:
		      = .
		    snapshotPointer. = item6
		    ulong local37 = 0
		    elementPointer2.m_value = local37
		      = .

		    System.Boolean boolean5 = .HasComponent()

		    if (boolean5 == False)
                goto INSN_1803DF02C
            endif
		      = .

		    ProjectM.Network.NetworkId item7 = .Item
		    elementPointer2.m_value = item7

		    INSN_1803DF02C:
		      = .
		    snapshotPointer. = item7
		    ulong local40 = 0
		    local9.m_value = local40
		      = .

		    System.Boolean boolean6 = .HasComponent()

		    if (boolean6 == False)
                goto INSN_1803DF06D
            endif
		      = .

		    ProjectM.Network.NetworkId item8 = .Item
		    local9.m_value = item8

		    INSN_1803DF06D:
		      = .
		    input.SnapshotArchetypeSize = item8

		    System.Boolean boolean7 = snapshotPointer.Equals()
		    System.Boolean local45 = boolean7 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local47 = boolean7 == False

		    System.Boolean boolean8 = snapshotPointer.Equals()
		    System.Boolean local50 = boolean8 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local52 = boolean8 == False

		    System.Boolean boolean9 = snapshotPointer.Equals()
		    System.Boolean local55 = boolean9 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local57 = boolean9 == False

		    System.Boolean boolean10 = snapshotPointer.Equals()
		    System.Boolean local60 = boolean10 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local62 = boolean10 == False

		    System.Boolean boolean11 = elementPointer2.Equals()
		    System.Boolean local65 = boolean11 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local67 = boolean11 == False

		    System.Boolean boolean12 = local9.Equals()
		    System.Boolean local70 = boolean12 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local72 = boolean12 == False

		    if (constant75 != 0)
                goto INSN_1803DF19F
            endif

		    INSN_1803DF19F:
		    snapshotPointer. = constant80
		    System.Int32 currentFrame = this.CurrentFrame
		      = .
		    snapshotPointer. = currentFrame

		    if (constant81 == 0)
                goto INSN_1803DF1CC
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803DF1CC:
		      = .
		    snapshotPointer. = currentFrame2

		    if (constant83 == 0)
                goto INSN_1803DF1E6
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803DF1E6:
		      = .
		    snapshotPointer. = currentFrame3

		    if (constant85 == 0)
                goto INSN_1803DF200
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803DF200:
		      = .
		    snapshotPointer. = currentFrame4

		    if (constant87 == 0)
                goto INSN_1803DF21A
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame

		    INSN_1803DF21A:
		      = .
		    snapshotPointer. = currentFrame5

		    if (constant89 == 0)
                goto INSN_1803DF233
            endif
		    System.Int32 currentFrame6 = this.CurrentFrame

		    INSN_1803DF233:
		      = .
		    snapshotPointer. = currentFrame6

		    if (constant91 == 0)
                goto INSN_1803DF24D
            endif
		    System.Int32 currentFrame7 = this.CurrentFrame

		    INSN_1803DF24D:
		      = .
		    snapshotPointer. = currentFrame7

		    if (local65 == False)
                goto INSN_1803DF261
            endif
		    System.Int32 currentFrame8 = this.CurrentFrame

		    INSN_1803DF261:
		      = .
		    snapshotPointer. = currentFrame8

		    if (constant94 == 0)
                goto INSN_1803DF27B
            endif
		    System.Int32 currentFrame9 = this.CurrentFrame

		    INSN_1803DF27B:
		      = .
		    snapshotPointer. = currentFrame9
		    System.Int32 currentFrame10 = this.CurrentFrame
		      = .
		    snapshotPointer. = currentFrame10

		    if (local72 == False)
                goto INSN_1803DF2A3
            endif
		    System.Int32 currentFrame11 = this.CurrentFrame

		    INSN_1803DF2A3:
		      = .
		    snapshotPointer. = currentFrame11

		    if (local72 == False)
                goto INSN_1803DF2F2
            endif
		    System.Int32 currentFrame12 = this.CurrentFrame
		      = currentFrame11.
		    elementPointer2.m_value = currentFrame12
		    currentFrame11.m_value = currentFrame12

		    INSN_1803DF2F2:
		    local9 += 1
		    local9 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_52_ServantConnectedCoffin(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ServantConnectedCoffin>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ServantConnectedCoffin>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803DF589
            endif

		    INSN_1803DF589:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803DF5BB
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803DF5BB:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_53_ServantCoffinstation(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ServantCoffinstation>()
		ulong local8 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ServantCoffinstation>()
		      = .
		      = .
		      = .
		      = .
		    System.Int64 local24 = local5 * 120
		      = .
		      = .
		      = .
		    snapshotPointer. = local5
		    ulong local25 = 0
		    elementPointer.m_value = local25

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        elementPointer.m_value = item3
		    endif
            
		      = .
		    snapshotPointer. = boolean
		      = .
		    elementPointer.m_value = boolean
		      = .
		    this.ChunkCommands = boolean
		      = .
		    componentArrayFromIndexInArchetype. = boolean
		      = .
		    local5.m_value = boolean
		      = .
		    input.SnapshotArchetypeSize = boolean
		      = .
		    elementPointer2.m_value = boolean
		      = .
		    snapshotPointer. = constant25
		      = .
		    snapshotPointer. = 
		      = .
		    snapshotPointer. = constant25
		      = .
		    snapshotPointer. = 
		      = .
		    snapshotPointer. = boolean
		      = .
		    snapshotPointer. = boolean

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    System.Boolean boolean3 = snapshotPointer.Equals()
		    System.Boolean local33 = boolean3 == False
		      = .

		    [instruction error - managed method being called is null]
		    System.Boolean local35 = snapshotPointer == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local37 = snapshotPointer == 0

		    System.Boolean boolean4 = this.Equals()
		    System.Boolean local40 = boolean4 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local42 = boolean4 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local44 = boolean4 == False

		    System.Boolean boolean5 = input.Equals()
		    System.Boolean local47 = boolean5 == False

		    System.Boolean boolean6 = elementPointer2.Equals(elementPointer) //(Byte obj)
		    System.Boolean local50 = boolean6 == False

		    System.Boolean boolean7 = elementPointer2.Equals()
		    System.Boolean local53 = boolean7 == False

		    [instruction error - managed method being called is null]
		      = .
		    System.Boolean local55 = boolean7 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local57 = boolean7 == False

		    if (constant49 != 0)
                goto INSN_1803DFA80
            endif

		    INSN_1803DFA80:
		    snapshotPointer. = constant54
		    System.Int32 currentFrame = this.CurrentFrame
		      = .
		    snapshotPointer. = currentFrame

		    if (constant55 == 0)
                goto INSN_1803DFAAE
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803DFAAE:
		      = .
		    snapshotPointer. = currentFrame2

		    if (constant57 == 0)
                goto INSN_1803DFAC7
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803DFAC7:
		      = .
		    snapshotPointer. = currentFrame3

		    if (constant59 == 0)
                goto INSN_1803DFAE0
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803DFAE0:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local42 == False)
                goto INSN_1803DFAF3
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame

		    INSN_1803DFAF3:
		      = .
		    snapshotPointer. = currentFrame5

		    if (local44 == False)
                goto INSN_1803DFB06
            endif
		    System.Int32 currentFrame6 = this.CurrentFrame

		    INSN_1803DFB06:
		      = .
		    snapshotPointer. = currentFrame6

		    if (local47 == False)
                goto INSN_1803DFB19
            endif
		    System.Int32 currentFrame7 = this.CurrentFrame

		    INSN_1803DFB19:
		      = .
		    snapshotPointer. = currentFrame7

		    if (local50 == False)
                goto INSN_1803DFB2C
            endif
		    System.Int32 currentFrame8 = this.CurrentFrame

		    INSN_1803DFB2C:
		      = .
		    snapshotPointer. = currentFrame8

		    if (constant65 == 0)
                goto INSN_1803DFB43
            endif
		    System.Int32 currentFrame9 = this.CurrentFrame

		    INSN_1803DFB43:
		      = .
		    snapshotPointer. = currentFrame9

		    if (local55 == False)
                goto INSN_1803DFB56
            endif
		    System.Int32 currentFrame10 = this.CurrentFrame

		    INSN_1803DFB56:
		      = .
		    snapshotPointer. = currentFrame10

		    if (local57 == False)
                goto INSN_1803DFB68
            endif
		    System.Int32 currentFrame11 = this.CurrentFrame

		    INSN_1803DFB68:
		      = .
		    snapshotPointer. = currentFrame11

		    if (local57 == False)
                goto INSN_1803DFBC0
            endif
		    System.Int32 currentFrame12 = this.CurrentFrame
		      = currentFrame11.
		    elementPointer2.m_value = currentFrame12
		      = local55.
		    currentFrame11.m_value = currentFrame12

		    INSN_1803DFBC0:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_54_SpawnSequenceForEntity(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Sequencer.SpawnSequenceForEntity>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_SpawnSequenceForEntity>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = snapshotPointer
		      = .
		    snapshotPointer. = snapshotPointer
		    ulong local26 = 0
		    elementPointer2.m_value = local26

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        elementPointer2.m_value = item3
		    endif
            
		      = .
		    snapshotPointer. = boolean
		    ulong local29 = 0
		    input.SnapshotArchetypeSize = local29
		      = .

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1803DFEB4
            endif
		      = .

		    ProjectM.Network.NetworkId item4 = .Item
		    input.SnapshotArchetypeSize = item4

		    INSN_1803DFEB4:

		    [instruction error - managed method being called is null]
		    System.Boolean local33 = item4 == 0

		    System.Boolean boolean3 = snapshotPointer.Equals()
		    System.Boolean local36 = boolean3 == False

		    System.Boolean boolean4 = elementPointer2.Equals()
		    System.Boolean local39 = boolean4 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local41 = boolean4 == False

		    System.Boolean boolean5 = input.Equals()
		    System.Boolean local44 = boolean5 == False

		    if (local33 != False)
                goto INSN_1803DFF3F
            endif

		    INSN_1803DFF3F:
		    snapshotPointer. = constant53

		    if (constant52 == 0)
                goto INSN_1803DFF57
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803DFF57:
		      = .
		    snapshotPointer. = currentFrame

		    if (local39 == False)
                goto INSN_1803DFF6A
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803DFF6A:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local41 == False)
                goto INSN_1803DFF7D
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803DFF7D:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local44 == False)
                goto INSN_1803DFF8F
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803DFF8F:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local44 == False)
                goto INSN_1803DFFCD
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame5
		    currentFrame4.m_value = currentFrame5

		    INSN_1803DFFCD:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_55_ScrollingCombatTextMessage(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ScrollingCombatTextMessage>()
		ulong local8 = 0

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ScrollingCombatTextMessage>()
		    System.Int64 local25 = local10 * 600
		      = .
		      = .
		      = .
		      = .
		    snapshotPointer. = snapshotPointer
		      = .
		    snapshotPointer. = snapshotPointer
		      = .
		    snapshotPointer. = constant25
		      = .
		    snapshotPointer. = snapshotPointer
		    ulong local28 = 0
		    snapshotPointer. = local28
		      = .

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)
		          = .

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		      = .
		    snapshotPointer. = boolean
		    ulong local31 = 0
		    snapshotPointer. = local31
		      = .

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1803E030D
            endif
		      = .

		    ProjectM.Network.NetworkId item4 = .Item
		    snapshotPointer. = item4

		    INSN_1803E030D:
		      = .
		    elementPointer.m_value = item4
		      = .
		    local10.m_value = item4

		    System.Boolean boolean3 = snapshotPointer.Equals()
		    System.Boolean local36 = boolean3 == False

		    System.Boolean boolean4 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local39 = boolean4 == False

		    System.Boolean boolean5 = snapshotPointer.Equals()
		    System.Boolean local42 = boolean5 == False

		    System.Boolean boolean6 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local45 = boolean6 == False

		    System.Boolean boolean7 = snapshotPointer.Equals()
		    System.Boolean local48 = boolean7 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local50 = boolean7 == False

		    System.Boolean boolean8 = snapshotPointer.Equals()
		    System.Boolean local53 = boolean8 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local55 = boolean8 == False

		    System.Boolean boolean9 = local10.Equals()
		    System.Boolean local58 = boolean9 == False

		    if (constant42 != 0)
                goto INSN_1803E0416
            endif

		    INSN_1803E0416:
		    snapshotPointer. = constant52

		    if (local10 == 0)
                goto INSN_1803E042C
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E042C:
		      = .
		    snapshotPointer. = currentFrame

		    if (constant54 == 0)
                goto INSN_1803E0446
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803E0446:
		      = .
		    snapshotPointer. = currentFrame2

		    if (constant56 == 0)
                goto INSN_1803E0460
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803E0460:
		      = .
		    snapshotPointer. = currentFrame3

		    if (constant58 == 0)
                goto INSN_1803E047A
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803E047A:
		      = .
		    snapshotPointer. = currentFrame4

		    if (constant60 == 0)
                goto INSN_1803E0494
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame

		    INSN_1803E0494:
		      = .
		    snapshotPointer. = currentFrame5

		    if (local53 == False)
                goto INSN_1803E04A8
            endif
		    System.Int32 currentFrame6 = this.CurrentFrame

		    INSN_1803E04A8:
		      = .
		    snapshotPointer. = currentFrame6

		    if (local55 == False)
                goto INSN_1803E04BB
            endif
		    System.Int32 currentFrame7 = this.CurrentFrame

		    INSN_1803E04BB:
		      = .
		    snapshotPointer. = currentFrame7

		    if (local58 == False)
                goto INSN_1803E04CE
            endif
		    System.Int32 currentFrame8 = this.CurrentFrame

		    INSN_1803E04CE:
		      = .
		    snapshotPointer. = currentFrame8

		    if (local58 == False)
                goto INSN_1803E0510
            endif
		      = .
		    System.Int32 currentFrame9 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame9
		      = local53.
		    currentFrame8.m_value = currentFrame9

		    INSN_1803E0510:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_56_Script_BloodAltar_TrackVBloodUnit_Shared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Script_BloodAltar_TrackVBloodUnit_Shared>()

		System.Int32 count = chunk.Count
		ulong local11 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Script_BloodAltar_TrackVBloodUnit_Shared>()
		      = .
		    snapshotPointer. = snapshotPointer
		      = .
		    snapshotPointer. = snapshotPointer

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local29 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local31 = boolean == False

		    if (local29 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local31 == False)
                goto INSN_1803E07A1
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E07A1:
		      = .
		    snapshotPointer. = currentFrame

		    if (local31 == False)
                goto INSN_1803E07D6
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803E07D6:
		    local11 += 1
		    local11 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_57_Salvagestation(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Salvagestation>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Salvagestation>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = local5
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype
		    ulong local26 = 0
		    snapshotPointer. = local26

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		    ulong local29 = 0
		    elementPointer2.m_value = local29
		      = .

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1803E0AA4
            endif
		      = .

		    ProjectM.Network.NetworkId item4 = .Item
		    elementPointer2.m_value = item4

		    INSN_1803E0AA4:
		      = .
		    local5.m_value = item4
		      = .
		    snapshotPointer. = item4

		    [instruction error - managed method being called is null]
		    System.Boolean local33 = item4 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local35 = item4 == 0

		    System.Boolean boolean3 = snapshotPointer.Equals()
		    System.Boolean local38 = boolean3 == False

		    System.Boolean boolean4 = elementPointer2.Equals()
		    System.Boolean local41 = boolean4 == False

		    System.Boolean boolean5 = local5.Equals()
		      = .
		    System.Boolean local44 = boolean5 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local46 = boolean5 == False

		    if (constant56 != 0)
                goto INSN_1803E0B74
            endif

		    INSN_1803E0B74:
		    snapshotPointer. = constant60

		    if (constant59 == 0)
                goto INSN_1803E0B8E
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E0B8E:
		      = .
		    snapshotPointer. = currentFrame

		    if (local38 == False)
                goto INSN_1803E0BA0
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803E0BA0:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local41 == False)
                goto INSN_1803E0BB3
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803E0BB3:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local44 == False)
                goto INSN_1803E0BC6
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803E0BC6:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local46 == False)
                goto INSN_1803E0BD8
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame

		    INSN_1803E0BD8:
		      = .
		    snapshotPointer. = currentFrame5

		    if (local46 == False)
                goto INSN_1803E0C17
            endif
		    System.Int32 currentFrame6 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame6
		    currentFrame5.m_value = currentFrame6

		    INSN_1803E0C17:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_60_RespawnPointOwner(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.RespawnPointOwner>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_RespawnPointOwner>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803E16E9
            endif

		    INSN_1803E16E9:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803E171B
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803E171B:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_61_RespawnPoint(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.RespawnPoint>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_RespawnPoint>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803E19B9
            endif

		    INSN_1803E19B9:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803E19EB
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803E19EB:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_62_RespawnCharacter(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.RespawnCharacter>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_RespawnCharacter>()
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = 0
		    elementPointer2.m_value = constant29

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = constant29 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local29 = constant29 == 0

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local29 == False)
                goto INSN_1803E1C7B
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E1C7B:
		      = .
		    snapshotPointer. = currentFrame

		    if (local29 == False)
                goto INSN_1803E1CAA
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803E1CAA:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_65_Refinementstation(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Refinementstation>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Refinementstation>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = local5
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype
		    ulong local26 = 0
		    snapshotPointer. = local26

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		    ulong local29 = 0
		    elementPointer2.m_value = local29
		      = .

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1803E24B4
            endif
		      = .

		    ProjectM.Network.NetworkId item4 = .Item
		    elementPointer2.m_value = item4

		    INSN_1803E24B4:
		      = .
		    local5.m_value = item4
		      = .
		    snapshotPointer. = item4

		    [instruction error - managed method being called is null]
		    System.Boolean local33 = item4 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local35 = item4 == 0

		    System.Boolean boolean3 = snapshotPointer.Equals()
		    System.Boolean local38 = boolean3 == False

		    System.Boolean boolean4 = elementPointer2.Equals()
		    System.Boolean local41 = boolean4 == False

		    System.Boolean boolean5 = local5.Equals()
		      = .
		    System.Boolean local44 = boolean5 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local46 = boolean5 == False

		    if (constant56 != 0)
                goto INSN_1803E2584
            endif

		    INSN_1803E2584:
		    snapshotPointer. = constant60

		    if (constant59 == 0)
                goto INSN_1803E259E
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E259E:
		      = .
		    snapshotPointer. = currentFrame

		    if (local38 == False)
                goto INSN_1803E25B0
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803E25B0:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local41 == False)
                goto INSN_1803E25C3
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803E25C3:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local44 == False)
                goto INSN_1803E25D6
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803E25D6:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local46 == False)
                goto INSN_1803E25E8
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame

		    INSN_1803E25E8:
		      = .
		    snapshotPointer. = currentFrame5

		    if (local46 == False)
                goto INSN_1803E2627
            endif
		    System.Int32 currentFrame6 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame6
		    currentFrame5.m_value = currentFrame6

		    INSN_1803E2627:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_70_Pylonstation(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Pylonstation>()
		ulong local8 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Pylonstation>()
		    System.Int32 frameChangedArchetypeSize = input.FrameChangedArchetypeSize
		      = frameChangedArchetypeSize.
		      = frameChangedArchetypeSize.
		      = frameChangedArchetypeSize.
		    System.Int32 0 = 0
		     += componentArrayFromIndexInArchetype
		    System.Int32 m_BatchStartEntityIndex = chunk.m_BatchStartEntityIndex
		    frameChangedArchetypeSize.m_value = m_BatchStartEntityIndex
		      = chunk.
		    elementPointer.m_value = m_BatchStartEntityIndex
		    elementPointer2.m_value = constant25
		      = chunk.
		    local5.m_value = constant25
		      = chunk.
		    input.SnapshotArchetypeSize = constant25
		      = chunk.
		    chunkAccessors.SnapshotFrameChangedAccessor = constant25
		    System.Int32 m_BatchEntityCount = chunk.m_BatchEntityCount
		      = chunk.
		    componentArrayFromIndexInArchetype. = m_BatchEntityCount
		      = chunk.
		    frameChangedArchetypeSize. = m_BatchEntityCount
		      = chunk.
		    frameChangedArchetypeSize. = m_BatchEntityCount
		      = chunk.
		    frameChangedArchetypeSize. = m_BatchEntityCount
		    Unity.Entities.EntityComponentStore* m_EntityComponentStore = chunk.m_EntityComponentStore
		    frameChangedArchetypeSize. = m_EntityComponentStore
		      = chunk.
		    frameChangedArchetypeSize. = m_EntityComponentStore
		      = chunk.
		    frameChangedArchetypeSize. = m_EntityComponentStore
		      = chunk.
		    frameChangedArchetypeSize. = m_EntityComponentStore

		    System.Boolean boolean = frameChangedArchetypeSize.Equals()
		    System.Boolean local31 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local33 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local35 = boolean == False

		    System.Boolean boolean2 = local5.Equals()
		    System.Boolean local38 = boolean2 == False

		    System.Boolean boolean3 = input.Equals()
		    System.Boolean local41 = boolean3 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local43 = boolean3 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local45 = boolean3 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local47 = boolean3 == False

		    System.Boolean boolean4 = componentArrayFromIndexInArchetype.Equals()
		    System.Boolean local50 = boolean4 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local52 = boolean4 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local54 = boolean4 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local56 = boolean4 == False

		    System.Boolean boolean5 = componentArrayFromIndexInArchetype.Equals()
		      = elementPointer.
		    System.Boolean local59 = boolean5 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local61 = boolean5 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local63 = boolean5 == False

		    if (constant53 == 0)
		    endif
            

		    if ( == 0)
                goto INSN_1803E3764
            endif
		      = elementPointer2.

		    INSN_1803E3764:

		    if (constant57 == 0)
                goto INSN_1803E377D
            endif
		      = elementPointer2.

		    INSN_1803E377D:

		    if (local38 == False)
                goto INSN_1803E3790
            endif
		      = elementPointer2.

		    INSN_1803E3790:

		    if (local41 == False)
                goto INSN_1803E37A3
            endif
		      = elementPointer2.

		    INSN_1803E37A3:

		    if (local43 == False)
                goto INSN_1803E37B6
            endif
		      = elementPointer2.

		    INSN_1803E37B6:

		    if (local45 == False)
                goto INSN_1803E37C9
            endif
		      = elementPointer2.

		    INSN_1803E37C9:

		    if (local47 == False)
                goto INSN_1803E37DC
            endif
		      = elementPointer2.

		    INSN_1803E37DC:

		    if (constant64 == 0)
                goto INSN_1803E37F5
            endif
		      = elementPointer2.

		    INSN_1803E37F5:

		    if (constant66 == 0)
                goto INSN_1803E380E
            endif
		      = elementPointer2.

		    INSN_1803E380E:

		    if (constant68 == 0)
                goto INSN_1803E3825
            endif
		      = elementPointer2.

		    INSN_1803E3825:

		    if ( == 0)
                goto INSN_1803E383A
            endif
		      = elementPointer2.

		    INSN_1803E383A:

		    if ( == 0)
                goto INSN_1803E384F
            endif
		      = elementPointer2.

		    INSN_1803E384F:
		      = elementPointer2.

		    if (local63 == False)
                goto INSN_1803E3875
            endif
		      = elementPointer2.

		    INSN_1803E3875:

		    if (local63 == False)
                goto INSN_1803E38D0
            endif
		      = local41.
		      = elementPointer2.
		    local63.m_value = boolean5
		      = local43.

		    INSN_1803E38D0:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_71_ProjectileDestroyData(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ProjectileDestroyData>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ProjectileDestroyData>()
		    local10 += componentArrayFromIndexInArchetype
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant30

		    if (local26 == False)
                goto INSN_1803E3B16
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803E3B16:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_72_ProgressionMapper(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ProgressionMapper>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ProgressionMapper>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803E3DA9
            endif

		    INSN_1803E3DA9:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803E3DDB
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803E3DDB:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_77_Prisonstation(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Prisonstation>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Prisonstation>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = local5
		      = .
		    elementPointer.m_value = componentArrayFromIndexInArchetype
		    snapshotPointer. = constant29

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = constant29 == 0

		    System.Boolean boolean = elementPointer.Equals()
		      = .
		    System.Boolean local29 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local31 = boolean == False

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant36

		    if (local29 == False)
                goto INSN_1803E4AA4
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E4AA4:
		      = .
		    snapshotPointer. = currentFrame

		    if (local31 == False)
                goto INSN_1803E4AB6
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803E4AB6:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local31 == False)
                goto INSN_1803E4AEC
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803E4AEC:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_78_PrisonCell(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.PrisonCell>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_PrisonCell>()
		    ulong local25 = 0
		    snapshotPointer. = local25

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803E4D72
            endif

		    INSN_1803E4D72:
		    snapshotPointer. = constant41

		    if (local30 == False)
                goto INSN_1803E4DA4
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803E4DA4:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_79_PlayerMapIcon(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.PlayerMapIcon>()
		ulong local9 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_PlayerMapIcon>()
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    snapshotPointer. = constant28
		    snapshotPointer. = 
		    snapshotPointer. = 
		    snapshotPointer. = 

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local28 == False)
                goto INSN_1803E5065
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803E5065:
		    local9 += 1
		    local9 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_80_PlayerCharacter(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.PlayerCharacter>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_PlayerCharacter>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803E5549
            endif

		    INSN_1803E5549:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803E557B
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803E557B:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_81_PlaceTilemodelAbility(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.PlaceTilemodelAbility>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_PlaceTilemodelAbility>()
		      = .
		      = .
		    snapshotPointer. = local6
		      = .
		    snapshotPointer. = local6
		      = .
		    snapshotPointer. = local6
		    ulong local27 = 0
		    input.SnapshotArchetypeSize = local27

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        input.SnapshotArchetypeSize = item3
		    endif
            

		    [instruction error - managed method being called is null]
		      = .
		    System.Boolean local31 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local33 = local26 == 0

		    System.Boolean boolean2 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local36 = boolean2 == False

		    System.Boolean boolean3 = input.Equals()
		    System.Boolean local39 = boolean3 == False

		    if (constant45 != 0)
                goto INSN_1803E58D9
            endif

		    INSN_1803E58D9:
		    snapshotPointer. = constant49

		    if (constant48 == 0)
                goto INSN_1803E58F3
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E58F3:
		      = .
		    snapshotPointer. = currentFrame

		    if (local36 == False)
                goto INSN_1803E5906
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803E5906:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local39 == False)
                goto INSN_1803E5918
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803E5918:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local39 == False)
                goto INSN_1803E594F
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		    currentFrame3.m_value = currentFrame4

		    INSN_1803E594F:
		    local6 += 1
		    local6 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_82_PlacementDestroyData(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.PlacementDestroyData>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_PlacementDestroyData>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local5

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local26 == False)
                goto INSN_1803E5BAB
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803E5BAB:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_84_PavementBonusSource(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.PavementBonusSource>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_PavementBonusSource>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local28 == False)
                goto INSN_1803E607D
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803E607D:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_85_PavementBonus(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.PavementBonus>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_PavementBonus>()
		    ulong local21 = 0
		    snapshotPointer. = local10
		    componentArrayFromIndexInArchetype. = local21

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = componentArrayFromIndexInArchetype == 0

		    System.Boolean boolean = componentArrayFromIndexInArchetype.Equals()
		    System.Boolean local30 = boolean == False

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local30 == False)
                goto INSN_1803E62F9
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E62F9:
		      = .
		    snapshotPointer. = currentFrame

		    if (local30 == False)
                goto INSN_1803E6327
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803E6327:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_86_NPCServantColorIndex(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)

		if (constant1 == 0)
		endif
        
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.NPCServantColorIndex>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count <= 0)
            goto INSN_1803E658E
        endif

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_NPCServantColorIndex>()
		local10 += componentArrayFromIndexInArchetype
		snapshotPointer. = local10

		[instruction error - managed method being called is null]
		System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		if (local26 != False)
            goto INSN_1803E6549
        endif

		INSN_1803E6549:
		snapshotPointer. = constant32

		if (local26 == False)
            goto INSN_1803E6566
        endif
		System.Int32 currentFrame = this.CurrentFrame
		elementPointer2.m_value = currentFrame
		Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		lastFrameChangedArray.m_Buffer = currentFrame

		INSN_1803E6566:
		local10 += 1
		local10 += 1

		INSN_1803E658E:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_87_NetworkedSpawnChainChild(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.NetworkedSpawnChainChild>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_NetworkedSpawnChainChild>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803E67F9
            endif

		    INSN_1803E67F9:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803E682B
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803E682B:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_88_UserHeartCount(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Network.UserHeartCount>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_UserHeartCount>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local26 == False)
                goto INSN_1803E6A89
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803E6A89:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_89_User(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Network.User>()
		ulong local8 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_User>()
		    ulong local20 = 0
		      = .
		      = .
		    System.Int64 local25 = local5 * 136
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    snapshotPointer. = constant26
		    snapshotPointer. = 
		    snapshotPointer. = 
		    snapshotPointer. = 
		    snapshotPointer. = constant29
		      = .
		    snapshotPointer. = constant29
		      = .
		    snapshotPointer. = constant29
		      = .
		    snapshotPointer. = constant29
		    ulong local27 = 0
		    snapshotPointer. = local27
		      = .

		    System.Boolean boolean = .HasComponent(local20) //(Entity entity)

		    if (boolean != False)
		          = .

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		      = .
		    input.SnapshotArchetypeSize = boolean
		      = .
		    snapshotPointer. = boolean

		    System.Boolean boolean2 = snapshotPointer.Equals(local20) //(FixedString64 other)
		    System.Boolean local32 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local34 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local36 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local38 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local40 = boolean2 == False

		    System.Boolean boolean3 = snapshotPointer.Equals(local20) //(NetworkId other)
		    System.Boolean local43 = boolean3 == False

		    [instruction error - managed method being called is null]
		      = .
		    System.Boolean local45 = boolean3 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local47 = boolean3 == False

		    if (local20 != 0)
                goto INSN_1803E6E69
            endif

		    INSN_1803E6E69:
		    snapshotPointer. = constant46

		    if (snapshotPointer == 0)
                goto INSN_1803E6E82
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E6E82:
		      = .
		    snapshotPointer. = currentFrame

		    if (constant48 == 0)
                goto INSN_1803E6E9B
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803E6E9B:
		      = .
		    snapshotPointer. = currentFrame2

		    if (constant50 == 0)
                goto INSN_1803E6EB4
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803E6EB4:
		      = .
		    snapshotPointer. = currentFrame3

		    if (constant52 == 0)
                goto INSN_1803E6ECD
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803E6ECD:
		      = .
		    snapshotPointer. = currentFrame4

		    if (constant54 == 0)
                goto INSN_1803E6EE6
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame

		    INSN_1803E6EE6:
		      = .
		    snapshotPointer. = currentFrame5

		    if (local45 == False)
                goto INSN_1803E6EF9
            endif
		    System.Int32 currentFrame6 = this.CurrentFrame

		    INSN_1803E6EF9:
		      = .
		    snapshotPointer. = currentFrame6

		    if (local47 == False)
                goto INSN_1803E6F0B
            endif
		    System.Int32 currentFrame7 = this.CurrentFrame

		    INSN_1803E6F0B:
		      = .
		    snapshotPointer. = currentFrame7

		    if (local47 == False)
                goto INSN_1803E6F4F
            endif
		      = local45.
		    System.Int32 currentFrame8 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame8
		      = .
		    currentFrame7.m_value = currentFrame8

		    INSN_1803E6F4F:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_90_NetworkInterpolated_Shared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Network.NetworkInterpolated_Shared>()
		ulong local8 = 0

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_NetworkInterpolated_Shared>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = snapshotPointer
		    elementPointer.m_value = constant23
		    elementPointer. = 
		    snapshotPointer. = snapshotPointer
		    local10.m_value = constant23
		    local10. = 
		    input.SnapshotArchetypeSize = constant23
		    snapshotPointer. = 0

		    System.Boolean boolean = snapshotPointer.Equals(0) //(Double obj)
		    System.Boolean local29 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local31 = boolean == False

		    System.Boolean boolean2 = elementPointer.Equals(local5) //(Single obj)
		    System.Boolean local34 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local36 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local38 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local40 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local42 = boolean2 == False

		    if (constant35 == 0)
		    endif
            
		    snapshotPointer. = constant41

		    if (constant40 == 0)
                goto INSN_1803E75B2
            endif
		      = elementPointer2.

		    INSN_1803E75B2:
		      = .
		    snapshotPointer. = constant41

		    if (local34 == False)
                goto INSN_1803E75C6
            endif
		      = elementPointer2.

		    INSN_1803E75C6:
		      = .
		    snapshotPointer. = constant41

		    if (local36 == False)
                goto INSN_1803E75DB
            endif
		      = elementPointer2.

		    INSN_1803E75DB:
		      = .
		    snapshotPointer. = constant41

		    if (local38 == False)
                goto INSN_1803E75F0
            endif
		      = elementPointer2.

		    INSN_1803E75F0:
		      = .
		    snapshotPointer. = constant41

		    if (local40 == False)
                goto INSN_1803E7605
            endif
		      = elementPointer2.

		    INSN_1803E7605:
		      = .
		    snapshotPointer. = constant41

		    if (local42 == False)
                goto INSN_1803E7619
            endif
		      = elementPointer2.

		    INSN_1803E7619:
		      = .
		    snapshotPointer. = constant41

		    if (local42 == False)
                goto INSN_1803E765A
            endif
		      = local38.
		      = elementPointer2.
		      = .

		    INSN_1803E765A:
		    local10 += 1
		    local10 += 1
		     += 72
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_91_InputCommandState(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Network.InputCommandState>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_InputCommandState>()
		      = .
		      = .
		      = .
		    System.Int64 local28 = local10 * 100
		    snapshotPointer. = local10
		    input.SnapshotArchetypeSize = constant27
		    snapshotPointer. = local10
		    snapshotPointer. = local10

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local31 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local33 = boolean == False

		    System.Boolean boolean2 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local36 = boolean2 == False

		    System.Boolean boolean3 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local39 = boolean3 == False

		    if (constant38 == 0)
		    endif
            
		    snapshotPointer. = constant39

		    if (constant41 == 0)
                goto INSN_1803E79B5
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E79B5:
		      = .
		    snapshotPointer. = currentFrame

		    if (local36 == False)
                goto INSN_1803E79C9
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803E79C9:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local39 == False)
                goto INSN_1803E79DC
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803E79DC:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local39 == False)
                goto INSN_1803E7A17
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		    currentFrame3.m_value = currentFrame4

		    INSN_1803E7A17:
		    local10 += 1
		    local10 += 1
		     += 100
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_92_InputCommandDataProxy(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Network.InputCommandDataProxy>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_InputCommandDataProxy>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803E7CA9
            endif

		    INSN_1803E7CA9:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803E7CDB
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803E7CDB:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_93_InputCommandData(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Network.InputCommandData>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_InputCommandData>()
		    System.Int64 local25 = local10 * 56
		    snapshotPointer. = constant29
		      = .
		    elementPointer.m_value = local25

		    System.Boolean boolean = snapshotPointer.Equals(local25) //(Double obj)
		    System.Boolean local29 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local31 = boolean == False

		    if (local29 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local31 == False)
                goto INSN_1803E7F65
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E7F65:
		      = .
		    snapshotPointer. = currentFrame

		    if (local31 == False)
                goto INSN_1803E7F94
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803E7F94:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_94_NameableInteractable(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)

		if (constant1 == 0)
		endif
        
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.NameableInteractable>()
		ulong local9 = 0

		System.Int32 count = chunk.Count

		if (count <= 0)
            goto INSN_1803E828C
        endif

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_NameableInteractable>()
		  = .
		  = .
		  = .
		System.Int64 local25 = local9 * 66
		  = .
		  = .
		  = .
		snapshotPointer. = constant29
		snapshotPointer. = 
		snapshotPointer. = 
		snapshotPointer. = 

		System.Boolean boolean = snapshotPointer.Equals()
		System.Boolean local29 = boolean == False

		if (local29 != False)
            goto INSN_1803E822E
        endif

		INSN_1803E822E:
		snapshotPointer. = constant35

		if (local29 == False)
            goto INSN_1803E8255
        endif
		System.Int32 currentFrame = this.CurrentFrame
		elementPointer2.m_value = currentFrame
		Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		lastFrameChangedArray.m_Buffer = currentFrame

		INSN_1803E8255:
		local9 += 1
		local9 += 1

		INSN_1803E828C:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_95_Movement(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Movement>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Movement>()
		    System.Int64 local25 = local10 * 120
		      = .
		    snapshotPointer. = local25
		      = .
		    elementPointer2. = local25

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local29 = boolean == False

		    System.Boolean boolean2 = elementPointer2.Equals()
		    System.Boolean local33 = boolean2 == False

		    if (local29 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local33 == False)
                goto INSN_1803E8505
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E8505:
		      = .
		    snapshotPointer. = currentFrame

		    if (local33 == False)
                goto INSN_1803E8535
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803E8535:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_96_Mounter(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Mounter>()
		ulong local7 = 0
		ulong local8 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Mounter>()
		    System.Int32 frameChangedArchetypeSize = input.FrameChangedArchetypeSize
		    System.Int64 local24 = local8 * 108
		      = frameChangedArchetypeSize.
		      = frameChangedArchetypeSize.
		      = .
		    frameChangedArchetypeSize. = local8
		      = .
		    input.TypeIndexInArchetype = local8
		      = .
		    elementPointer2. = local8
		      = .
		    componentArrayFromIndexInArchetype. = componentArrayFromIndexInArchetype

		    System.Boolean boolean = frameChangedArchetypeSize.Equals()
		    System.Boolean local27 = boolean == False

		    System.Boolean boolean2 = input.Equals()
		    System.Boolean local30 = boolean2 == False

		    System.Boolean boolean3 = elementPointer2.Equals()
		    System.Boolean local33 = boolean3 == False
		    ulong local34 = 0

		    System.Boolean boolean4 = componentArrayFromIndexInArchetype.Equals()
		    System.Boolean local36 = boolean4 == False

		    if (constant29 == 0)
		    endif
            
		    snapshotPointer. = constant33

		    if (local34 == 0)
                goto INSN_1803E887E
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E887E:
		      = .
		    snapshotPointer. = currentFrame

		    if (local33 == False)
                goto INSN_1803E8892
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803E8892:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local36 == False)
                goto INSN_1803E88A5
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803E88A5:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local36 == False)
                goto INSN_1803E88D8
            endif
		      = local33.
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		      = elementPointer2.
		    currentFrame3.m_value = currentFrame4

		    INSN_1803E88D8:
		    local8 += 1
		    local8 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_97_MountBuff(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.MountBuff>()
		ulong local7 = 0

		System.Int32 count = chunk.Count
		ulong local9 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_MountBuff>()
		      = .
		      = .
		      = .
		      = .
		    System.Int32 0 = 0
		      = .
		      = count.
		    snapshotPointer. = 0
		    elementPointer.m_value = constant26
		      = count.
		    input.SnapshotArchetypeSize = constant26
		      = count.
		    local9.m_value = constant26
		      = count.
		    snapshotPointer. = constant26
		      = count.
		    snapshotPointer. = constant24
		      = count.
		    snapshotPointer. = 
		      = count.
		    snapshotPointer. = constant24
		      = count.
		    snapshotPointer. = 

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local27 = boolean == False

		    System.Boolean boolean2 = elementPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    System.Boolean boolean3 = input.Equals()
		    System.Boolean local33 = boolean3 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local35 = boolean3 == False

		    System.Boolean boolean4 = local9.Equals()
		    System.Boolean local38 = boolean4 == False
		    ulong local39 = 0

		    System.Boolean boolean5 = local9.Equals()
		    System.Boolean local41 = boolean5 == False

		    if (constant31 == 0)
		    endif
            
		    snapshotPointer. = constant38

		    if (local39 == 0)
                goto INSN_1803E8C4E
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E8C4E:
		      = .
		    snapshotPointer. = currentFrame

		    if (local33 == False)
                goto INSN_1803E8C65
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803E8C65:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local35 == False)
                goto INSN_1803E8C7D
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803E8C7D:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local38 == False)
                goto INSN_1803E8C95
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803E8C95:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local41 == False)
                goto INSN_1803E8CAC
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame

		    INSN_1803E8CAC:
		      = .
		    snapshotPointer. = currentFrame5

		    if (local41 == False)
                goto INSN_1803E8CF2
            endif
		    System.Int32 currentFrame6 = this.CurrentFrame
		      = currentFrame5.
		    elementPointer2.m_value = currentFrame6
		      = elementPointer2.
		    currentFrame5.m_value = currentFrame6

		    INSN_1803E8CF2:
		    local9 += 1
		    local9 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_98_Mountable(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Mountable>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Mountable>()
		      = .
		    System.Int64 local25 = local10 * 52
		      = .
		    snapshotPointer. = local10
		    elementPointer.m_value = constant28
		      = .
		    input.SnapshotArchetypeSize = snapshotPointer

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    System.Boolean boolean2 = elementPointer.Equals()
		    System.Boolean local31 = boolean2 == False

		    System.Boolean boolean3 = input.Equals()
		    System.Boolean local34 = boolean3 == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local31 == False)
                goto INSN_1803E8FB3
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E8FB3:
		      = .
		    snapshotPointer. = currentFrame

		    if (local34 == False)
                goto INSN_1803E8FC6
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803E8FC6:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local34 == False)
                goto INSN_1803E8FFD
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803E8FFD:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_99_MapIconTargetEntity(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.MapIconTargetEntity>()

		System.Int32 count = chunk.Count
		ulong local11 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_MapIconTargetEntity>()
		    ulong local26 = 0
		    snapshotPointer. = local26
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		      = .
		    elementPointer2.m_value = boolean

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local32 = boolean2 == False

		    System.Boolean boolean3 = ProjectM.Network.SyncNetworkId.Equals()
		    System.Boolean local35 = boolean3 == False

		    if (local32 != False)
                goto INSN_1803E92B9
            endif

		    INSN_1803E92B9:
		    snapshotPointer. = constant45

		    if (local35 == False)
                goto INSN_1803E92CA
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803E92CA:
		      = .
		    snapshotPointer. = currentFrame

		    if (local35 == False)
                goto INSN_1803E92FA
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803E92FA:
		    local11 += 1
		    local11 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_100_MapIconPosition(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.MapIconPosition>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_MapIconPosition>()
		    ulong local21 = 0
		    snapshotPointer. = local5

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = componentArrayFromIndexInArchetype == 0

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local27 == False)
                goto INSN_1803C2AED
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C2AED:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_101_MapCollision(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.MapCollision>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_MapCollision>()
		    System.Int64 local25 = local10 * 28
		      = .
		    snapshotPointer. = snapshotPointer
		    input.SnapshotArchetypeSize = constant29

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    System.Boolean boolean2 = input.Equals()
		    System.Boolean local31 = boolean2 == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local31 == False)
                goto INSN_1803C2D5E
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803C2D5E:
		      = .
		    snapshotPointer. = currentFrame

		    if (local31 == False)
                goto INSN_1803C2D92
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803C2D92:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_102_LifeTime(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.LifeTime>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_LifeTime>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local28 == False)
                goto INSN_1803C2FEC
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C2FEC:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_103_LifeLeech(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.LifeLeech>()
		ulong local7 = 0

		System.Int32 count = chunk.Count
		ulong local9 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_LifeLeech>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype
		      = .
		    local9. = componentArrayFromIndexInArchetype
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype

		    [instruction error - managed method being called is null]
		    System.Boolean local25 = componentArrayFromIndexInArchetype == 0

		    System.Boolean boolean = local9.Equals()
		    System.Boolean local28 = boolean == False

		    System.Boolean boolean2 = local9.Equals()
		    System.Boolean local31 = boolean2 == False
		    ulong local32 = 0

		    System.Boolean boolean3 = local9.Equals()
		    System.Boolean local34 = boolean3 == False

		    if (constant30 == 0)
		    endif
            
		    snapshotPointer. = constant34

		    if (local32 == 0)
                goto INSN_1803C3312
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803C3312:
		      = .
		    snapshotPointer. = currentFrame

		    if (local31 == False)
                goto INSN_1803C3326
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803C3326:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local34 == False)
                goto INSN_1803C3339
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803C3339:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local34 == False)
                goto INSN_1803C336C
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		      = .
		    componentFrameChangedIndex.m_value = currentFrame4

		    INSN_1803C336C:
		    local9 += 1
		    local9 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_104_LastTranslation(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.LastTranslation>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_LastTranslation>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local28 == False)
                goto INSN_1803C3606
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C3606:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_105_JumpFromCliffsTravelBuff(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.JumpFromCliffsTravelBuff>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_JumpFromCliffsTravelBuff>()
		    System.Int64 local26 = local10 * 0xC20
		      = .
		    snapshotPointer. = local10
		      = .
		    snapshotPointer. = local10

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local30 = boolean == False

		    System.Boolean boolean2 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local33 = boolean2 == False

		    if (local30 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local33 == False)
                goto INSN_1803C38BC
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803C38BC:
		      = .
		    snapshotPointer. = currentFrame

		    if (local33 == False)
                goto INSN_1803C38F4
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803C38F4:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_106_IsSpellControlled(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.IsSpellControlled>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_IsSpellControlled>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local27 = boolean == False

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local27 == False)
                goto INSN_1803C3B49
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C3B49:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_107_InventoryOwner(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.InventoryOwner>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_InventoryOwner>()
		      = .
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		      = .
		    elementPointer2.m_value = boolean

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local32 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803C3E03
            endif

		    INSN_1803C3E03:
		    snapshotPointer. = constant43

		    if (local32 == False)
                goto INSN_1803C3E14
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803C3E14:
		      = .
		    snapshotPointer. = currentFrame

		    if (local32 == False)
                goto INSN_1803C3E41
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803C3E41:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_109_InteractedUpon(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.InteractedUpon>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_InteractedUpon>()
		    local10 += elementPointer2
		    snapshotPointer. = constant28

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local26 == False)
                goto INSN_1803C43F4
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C43F4:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_110_HybridModelSeed(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Hybrid.HybridModelSeed>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_HybridModelSeed>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local26 == False)
                goto INSN_1803C48DA
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C48DA:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_111_DeathRagdollForce(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Hybrid.DeathRagdollForce>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_DeathRagdollForce>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local28 == False)
                goto INSN_1803C4B76
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C4B76:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_112_Height(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Height>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Height>()
		    System.Int32 0 = 0
		    snapshotPointer. = constant30

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local27 = boolean == False

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local27 == False)
                goto INSN_1803C4DD6
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C4DD6:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_113_Health(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Health>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Health>()
		      = .
		    snapshotPointer. = local10
		    elementPointer. = snapshotPointer
		    local10.m_value = snapshotPointer
		    snapshotPointer. = snapshotPointer
		    snapshotPointer. = snapshotPointer

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = snapshotPointer == 0

		    System.Boolean boolean = elementPointer.Equals()
		    System.Boolean local31 = boolean == False

		    System.Boolean boolean2 = local10.Equals()
		    System.Boolean local34 = boolean2 == False

		    System.Boolean boolean3 = local10.Equals()
		    System.Boolean local37 = boolean3 == False

		    System.Boolean boolean4 = local10.Equals()
		    System.Boolean local40 = boolean4 == False

		    if (constant38 == 0)
		    endif
            
		    snapshotPointer. = constant39

		    if (constant41 == 0)
                goto INSN_1803C510F
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803C510F:
		      = .
		    snapshotPointer. = currentFrame

		    if (local34 == False)
                goto INSN_1803C5123
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803C5123:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local37 == False)
                goto INSN_1803C5138
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803C5138:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local40 == False)
                goto INSN_1803C514C
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803C514C:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local40 == False)
                goto INSN_1803C518A
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame5
		    currentFrame4.m_value = currentFrame5

		    INSN_1803C518A:
		    local10 += 1
		    local10 += 1
		     += 32
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_114_SpiderCocoon_DataShared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Gameplay.Scripting.SpiderCocoon_DataShared>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_SpiderCocoon_DataShared>()
		    System.Int32 0 = 0
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local26 == False)
                goto INSN_1803C53E8
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C53E8:
		    local10 += 1
		    local10 += 1
		     += 40
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_115_Script_Wounded_DataShared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Gameplay.Scripting.Script_Wounded_DataShared>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Script_Wounded_DataShared>()
		    System.Int32 0 = 0
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local26 == False)
                goto INSN_1803C5648
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C5648:
		    local10 += 1
		    local10 += 1
		     += 24
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_116_Script_Summon_Castle_DataShared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Script_Summon_Castle_DataShared>()
		    System.Int64 local25 = local10 * 88
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = snapshotPointer == 0

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local27 == False)
                goto INSN_1803C58A1
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C58A1:
		    local10 += 1
		    local10 += 1
		     += 88
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_117_Script_Siphon_Blood_Buff_DataShared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Gameplay.Scripting.Script_Siphon_Blood_Buff_DataShared>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Script_Siphon_Blood_Buff_DataShared>()
		    System.Int64 local25 = local10 * 28
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = snapshotPointer == 0

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local27 == False)
                goto INSN_1803C5AF1
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C5AF1:
		    local10 += 1
		    local10 += 1
		     += 28
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_118_Script_SetFlyingHeightVision_Buff_DataShared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Gameplay.Scripting.Script_SetFlyingHeightVision_Buff_DataShared>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Script_SetFlyingHeightVision_Buff_DataShared>()
		    System.Int32 0 = 0
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local26 == False)
                goto INSN_1803C5D48
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C5D48:
		    local10 += 1
		    local10 += 1
		     += 12
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_119_Script_GarlicAreaDebuff_DataShared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff_DataShared>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Script_GarlicAreaDebuff_DataShared>()
		    local10 += componentArrayFromIndexInArchetype
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant30

		    if (local26 == False)
                goto INSN_1803C5F86
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C5F86:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_120_Script_DamageZone_SingleTarget_Shared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_Shared>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Script_DamageZone_SingleTarget_Shared>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local28 == False)
                goto INSN_1803C642D
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C642D:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_122_Script_Blood_CrimsonBeam_DataShared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataShared>()

		System.Int32 count = chunk.Count
		ulong local11 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Script_Blood_CrimsonBeam_DataShared>()
		      = .
		      = .
		    snapshotPointer. = local11
		      = .
		    input.TypeIndexInArchetype = local11
		      = .
		    elementPointer2.m_value = local11

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local29 = boolean == False

		    System.Boolean boolean2 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local32 = boolean2 == False

		    System.Boolean boolean3 = elementPointer2.Equals()
		    System.Boolean local35 = boolean3 == False

		    if (local29 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local32 == False)
                goto INSN_1803C69C4
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803C69C4:
		      = .
		    snapshotPointer. = currentFrame

		    if (local35 == False)
                goto INSN_1803C69D7
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803C69D7:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local35 == False)
                goto INSN_1803C6A0F
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803C6A0F:
		    local11 += 1
		    local11 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_123_RotateOverTimeData(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Gameplay.Scripting.RotateOverTimeData>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_RotateOverTimeData>()
		      = .
		    System.Int64 local27 = local6 * 44
		      = .
		    snapshotPointer. = constant27
		    snapshotPointer. = constant30

		    [instruction error - managed method being called is null]
		      = .
		    System.Boolean local30 = constant30 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local32 = constant30 == 0

		    if (local30 == False)
		    endif
            
		    snapshotPointer. = constant35

		    if (local32 == False)
                goto INSN_1803C6CBA
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803C6CBA:
		      = .
		    snapshotPointer. = currentFrame

		    if (local32 == False)
                goto INSN_1803C6CE6
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803C6CE6:
		    local6 += 1
		    local6 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_124_Example_ExplosiveBarrel_DataShared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Gameplay.Scripting.Example_ExplosiveBarrel_DataShared>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Example_ExplosiveBarrel_DataShared>()
		    System.Int64 local25 = local10 * 216
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = snapshotPointer == 0

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local27 == False)
                goto INSN_1803C6F45
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C6F45:
		    local10 += 1
		    local10 += 1
		     += 216
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_126_AbilityChargeBuff_DataShared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Gameplay.Scripting.AbilityChargeBuff_DataShared>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityChargeBuff_DataShared>()
		    local10 += componentArrayFromIndexInArchetype
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant30

		    if (local26 == False)
                goto INSN_1803C7466
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C7466:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_127_Script_InspectTarget_Data(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Gameplay.Script_InspectTarget_Data>()
		ulong local9 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Script_InspectTarget_Data>()
		    snapshotPointer. = constant28

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local28 == False)
                goto INSN_1803C76DD
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C76DD:
		    local9 += 1
		    local9 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_129_FeedableInventory(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.FeedableInventory>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_FeedableInventory>()
		      = .
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		      = .
		    elementPointer.m_value = boolean
		      = .
		    local10.m_value = boolean
		      = .
		    input.SnapshotArchetypeSize = boolean

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local31 = boolean2 == False

		    System.Boolean boolean3 = elementPointer.Equals()
		    System.Boolean local34 = boolean3 == False

		    System.Boolean boolean4 = local10.Equals()
		    System.Boolean local37 = boolean4 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local39 = boolean4 == False

		    if (local31 != False)
                goto INSN_1803C7CF5
            endif

		    INSN_1803C7CF5:
		    snapshotPointer. = constant48

		    if (constant47 == 0)
                goto INSN_1803C7D0E
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803C7D0E:
		      = .
		    snapshotPointer. = currentFrame

		    if (local37 == False)
                goto INSN_1803C7D22
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803C7D22:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local39 == False)
                goto INSN_1803C7D36
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803C7D36:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local39 == False)
                goto INSN_1803C7D71
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		    currentFrame3.m_value = currentFrame4

		    INSN_1803C7D71:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_130_FadeToBlack_Manual(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.FadeToBlack_Manual>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_FadeToBlack_Manual>()
		    snapshotPointer. = constant28

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = snapshotPointer == 0

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local27 == False)
                goto INSN_1803C8325
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C8325:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_131_FactionReference(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.FactionReference>()
		ulong local9 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_FactionReference>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local27 = boolean == False

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local27 == False)
                goto INSN_1803C85B7
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803C85B7:
		    local9 += 1
		    local9 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_132_Experience(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Experience>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Experience>()
		      = .
		    snapshotPointer. = local10
		    local10.m_value = local10
		    input.SnapshotArchetypeSize = local10
		    snapshotPointer. = local10
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = local10 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local29 = local10 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local31 = local10 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local33 = local10 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local35 = local10 == 0

		    if (constant37 == 0)
		    endif
            
		    snapshotPointer. = constant38

		    if (constant40 == 0)
                goto INSN_1803C88B5
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803C88B5:
		      = .
		    snapshotPointer. = currentFrame

		    if (local31 == False)
                goto INSN_1803C88C8
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803C88C8:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local33 == False)
                goto INSN_1803C88DB
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803C88DB:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local35 == False)
                goto INSN_1803C88ED
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803C88ED:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local35 == False)
                goto INSN_1803C892A
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame5
		    currentFrame4.m_value = currentFrame5

		    INSN_1803C892A:
		    local10 += 1
		    local10 += 1
		     += 64
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_133_Equippable(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Equippable>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Equippable>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803C8BC9
            endif

		    INSN_1803C8BC9:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803C8BFB
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803C8BFB:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_134_Equipment(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Equipment>()
		ulong local7 = 0

		System.Int32 count = chunk.Count
		ulong local9 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Equipment>()
		      = .
		      = .
		    ulong local24 = 0
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    snapshotPointer. = local24
		    System.Int64 local25 = local9 * 232

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		      = .
		    snapshotPointer. = boolean
		    ulong local28 = 0
		    snapshotPointer. = local28
		      = .

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1803C8F0D
            endif
		      = .

		    ProjectM.Network.NetworkId item4 = .Item
		    snapshotPointer. = item4

		    INSN_1803C8F0D:
		      = .
		    snapshotPointer. = item4
		    ulong local31 = 0
		    snapshotPointer. = local31
		      = .

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_1803C8F51
            endif
		      = .

		    ProjectM.Network.NetworkId item5 = .Item
		    snapshotPointer. = item5

		    INSN_1803C8F51:
		      = .
		    snapshotPointer. = item5
		    ulong local34 = 0
		    snapshotPointer. = local34
		      = .

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)
                goto INSN_1803C8F92
            endif
		      = .

		    ProjectM.Network.NetworkId item6 = .Item
		    snapshotPointer. = item6

		    INSN_1803C8F92:
		      = .
		    snapshotPointer. = item6
		    ulong local37 = 0
		    snapshotPointer. = local37
		      = .

		    System.Boolean boolean5 = .HasComponent()

		    if (boolean5 == False)
                goto INSN_1803C8FD0
            endif
		      = .

		    ProjectM.Network.NetworkId item7 = .Item
		    snapshotPointer. = item7

		    INSN_1803C8FD0:
		      = .
		    snapshotPointer. = item7
		      = .
		    snapshotPointer. = item7
		    ulong local40 = 0
		    snapshotPointer. = local40
		      = .

		    System.Boolean boolean6 = .HasComponent()

		    if (boolean6 == False)
                goto INSN_1803C9028
            endif
		      = .

		    ProjectM.Network.NetworkId item8 = .Item
		    snapshotPointer. = item8

		    INSN_1803C9028:
		      = .
		    snapshotPointer. = item8
		    ulong local43 = 0
		    snapshotPointer. = local43
		      = .

		    System.Boolean boolean7 = .HasComponent()

		    if (boolean7 == False)
                goto INSN_1803C9066
            endif
		      = .

		    ProjectM.Network.NetworkId item9 = .Item
		    snapshotPointer. = item9

		    INSN_1803C9066:
		      = .
		    snapshotPointer. = item9
		    ulong local46 = 0
		    snapshotPointer. = local46
		      = .

		    System.Boolean boolean8 = .HasComponent()

		    if (boolean8 == False)
                goto INSN_1803C90A4
            endif
		      = .

		    ProjectM.Network.NetworkId item10 = .Item
		    snapshotPointer. = item10

		    INSN_1803C90A4:
		      = .
		    snapshotPointer. = item10
		    ulong local49 = 0
		    elementPointer2.m_value = local49
		      = .

		    System.Boolean boolean9 = .HasComponent()

		    if (boolean9 == False)
                goto INSN_1803C90E6
            endif
		      = .

		    ProjectM.Network.NetworkId item11 = .Item
		    elementPointer2.m_value = item11

		    INSN_1803C90E6:
		      = .
		    ulong local52 = 0
		    snapshotPointer. = item11
		      = .
		    snapshotPointer. = item11
		      = .
		    snapshotPointer. = item11
		    snapshotPointer. = local52
		      = .

		    System.Boolean boolean10 = .HasComponent()

		    if (boolean10 == False)
                goto INSN_1803C9167
            endif
		      = .

		    ProjectM.Network.NetworkId item12 = .Item
		    snapshotPointer. = item12

		    INSN_1803C9167:
		      = .
		    local9.m_value = item12

		    System.Boolean boolean11 = snapshotPointer.Equals()
		    System.Boolean local57 = boolean11 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local59 = boolean11 == False

		    System.Boolean boolean12 = snapshotPointer.Equals()
		    System.Boolean local62 = boolean12 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local64 = boolean12 == False

		    System.Boolean boolean13 = snapshotPointer.Equals()
		    System.Boolean local67 = boolean13 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local69 = boolean13 == False

		    System.Boolean boolean14 = snapshotPointer.Equals()
		    System.Boolean local72 = boolean14 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local74 = boolean14 == False

		    System.Boolean boolean15 = snapshotPointer.Equals()
		    System.Boolean local77 = boolean15 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local79 = boolean15 == False

		    System.Boolean boolean16 = snapshotPointer.Equals()
		    System.Boolean local82 = boolean16 == False

		    System.Boolean boolean17 = snapshotPointer.Equals()
		    System.Boolean local85 = boolean17 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local87 = boolean17 == False

		    System.Boolean boolean18 = snapshotPointer.Equals()
		    System.Boolean local90 = boolean18 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local92 = boolean18 == False

		    System.Boolean boolean19 = snapshotPointer.Equals()
		    System.Boolean local95 = boolean19 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local97 = boolean19 == False

		    System.Boolean boolean20 = elementPointer2.Equals()
		    System.Boolean local100 = boolean20 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local102 = boolean20 == False

		    System.Boolean boolean21 = elementPointer2.Equals()
		    System.Boolean local105 = boolean21 == False

		    System.Boolean boolean22 = elementPointer2.Equals()
		    System.Boolean local108 = boolean22 == False

		    System.Boolean boolean23 = elementPointer2.Equals()
		    System.Boolean local111 = boolean23 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local113 = boolean23 == False

		    if (constant105 != 0)
                goto INSN_1803C93D3
            endif

		    INSN_1803C93D3:
		    snapshotPointer. = constant109

		    if ( == 0)
                goto INSN_1803C93E7
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803C93E7:
		      = .
		    snapshotPointer. = currentFrame

		    if (constant110 == 0)
                goto INSN_1803C9401
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803C9401:
		      = .
		    snapshotPointer. = currentFrame2

		    if (constant112 == 0)
                goto INSN_1803C941B
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803C941B:
		      = .
		    snapshotPointer. = currentFrame3

		    if (constant114 == 0)
                goto INSN_1803C9435
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803C9435:
		      = .
		    snapshotPointer. = currentFrame4

		    if (constant116 == 0)
                goto INSN_1803C944F
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame

		    INSN_1803C944F:
		      = .
		    snapshotPointer. = currentFrame5

		    if (constant118 == 0)
                goto INSN_1803C9467
            endif
		    System.Int32 currentFrame6 = this.CurrentFrame

		    INSN_1803C9467:
		      = .
		    snapshotPointer. = currentFrame6

		    if (constant120 == 0)
                goto INSN_1803C9480
            endif
		    System.Int32 currentFrame7 = this.CurrentFrame

		    INSN_1803C9480:
		      = .
		    snapshotPointer. = currentFrame7

		    if (constant122 == 0)
                goto INSN_1803C949A
            endif
		    System.Int32 currentFrame8 = this.CurrentFrame

		    INSN_1803C949A:
		      = .
		    snapshotPointer. = currentFrame8

		    if (constant124 == 0)
                goto INSN_1803C94B4
            endif
		    System.Int32 currentFrame9 = this.CurrentFrame

		    INSN_1803C94B4:
		      = .
		    snapshotPointer. = currentFrame9

		    if ( == 0)
                goto INSN_1803C94CA
            endif
		    System.Int32 currentFrame10 = this.CurrentFrame

		    INSN_1803C94CA:
		      = .
		    snapshotPointer. = currentFrame10

		    if ( == 0)
                goto INSN_1803C94E0
            endif
		    System.Int32 currentFrame11 = this.CurrentFrame

		    INSN_1803C94E0:
		      = .
		    snapshotPointer. = currentFrame11

		    if ( == 0)
                goto INSN_1803C94F6
            endif
		    System.Int32 currentFrame12 = this.CurrentFrame

		    INSN_1803C94F6:
		      = .
		    snapshotPointer. = currentFrame12

		    if ( == 0)
                goto INSN_1803C950C
            endif
		    System.Int32 currentFrame13 = this.CurrentFrame

		    INSN_1803C950C:
		      = .
		    snapshotPointer. = currentFrame13

		    if ( == 0)
                goto INSN_1803C9522
            endif
		    System.Int32 currentFrame14 = this.CurrentFrame

		    INSN_1803C9522:
		      = .
		    snapshotPointer. = currentFrame14

		    if ( == 0)
                goto INSN_1803C9538
            endif
		    System.Int32 currentFrame15 = this.CurrentFrame

		    INSN_1803C9538:
		      = .
		    snapshotPointer. = currentFrame15

		    if ( == 0)
                goto INSN_1803C954E
            endif
		    System.Int32 currentFrame16 = this.CurrentFrame

		    INSN_1803C954E:
		      = .
		    snapshotPointer. = currentFrame16

		    if ( == 0)
                goto INSN_1803C9564
            endif
		    System.Int32 currentFrame17 = this.CurrentFrame

		    INSN_1803C9564:
		      = .
		    snapshotPointer. = currentFrame17

		    if ( == 0)
                goto INSN_1803C957A
            endif
		    System.Int32 currentFrame18 = this.CurrentFrame

		    INSN_1803C957A:
		      = .
		    snapshotPointer. = currentFrame18

		    if ( == 0)
                goto INSN_1803C9590
            endif
		    System.Int32 currentFrame19 = this.CurrentFrame

		    INSN_1803C9590:
		      = .
		    snapshotPointer. = currentFrame19
		    System.Int32 currentFrame20 = this.CurrentFrame
		      = .
		    snapshotPointer. = currentFrame20
		    System.Int32 currentFrame21 = this.CurrentFrame
		      = .
		    snapshotPointer. = currentFrame21

		    if (local113 == False)
                goto INSN_1803C95D3
            endif
		    System.Int32 currentFrame22 = this.CurrentFrame

		    INSN_1803C95D3:
		      = .
		    snapshotPointer. = currentFrame22

		    if (local113 == False)
                goto INSN_1803C965A
            endif
		      = .
		    System.Int32 currentFrame23 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame23
		    currentFrame22.m_value = currentFrame23

		    INSN_1803C965A:
		    local9 += 1
		    local9 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_135_EntityOwner(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.EntityOwner>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_EntityOwner>()
		    ulong local21 = 0
		    ulong local25 = 0
		    snapshotPointer. = local25

		    System.Boolean boolean = .HasComponent(local21) //(Entity entity)

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803C98E4
            endif

		    INSN_1803C98E4:
		    snapshotPointer. = constant40

		    if (local30 == False)
                goto INSN_1803C9911
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    componentFrameChangedIndex.m_value = currentFrame

		    INSN_1803C9911:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_136_EntityCreator(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.EntityCreator>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_EntityCreator>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803C9BA9
            endif

		    INSN_1803C9BA9:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803C9BDB
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803C9BDB:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_137_Energy(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Energy>()
		ulong local7 = 0

		System.Int32 count = chunk.Count
		ulong local9 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Energy>()
		    System.Int32 frameChangedArchetypeSize = input.FrameChangedArchetypeSize
		      = frameChangedArchetypeSize.
		    System.Int32 0 = 0
		      = .
		    frameChangedArchetypeSize. = componentArrayFromIndexInArchetype
		      = .
		    elementPointer. = componentArrayFromIndexInArchetype
		      = .
		    local9. = componentArrayFromIndexInArchetype
		      = .
		    input.SnapshotArchetypeSize = componentArrayFromIndexInArchetype

		    System.Boolean boolean = frameChangedArchetypeSize.Equals()
		    System.Boolean local26 = boolean == False

		    System.Boolean boolean2 = elementPointer.Equals()
		    System.Boolean local29 = boolean2 == False

		    System.Boolean boolean3 = local9.Equals()
		    System.Boolean local32 = boolean3 == False
		    ulong local33 = 0

		    System.Boolean boolean4 = input.Equals()
		    System.Boolean local35 = boolean4 == False

		    if (constant29 == 0)
		    endif
            
		    snapshotPointer. = constant34

		    if (local33 == 0)
                goto INSN_1803C9F1A
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803C9F1A:
		      = .
		    snapshotPointer. = currentFrame

		    if (local32 == False)
                goto INSN_1803C9F2F
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803C9F2F:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local35 == False)
                goto INSN_1803C9F44
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803C9F44:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local35 == False)
                goto INSN_1803C9F78
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		      = .
		    componentFrameChangedIndex.m_value = currentFrame4

		    INSN_1803C9F78:
		    local9 += 1
		    local9 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_138_Emoter(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Emoter>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Emoter>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local27 = boolean == False

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local27 == False)
                goto INSN_1803CA1C9
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803CA1C9:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_139_EditableTileModel(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.EditableTileModel>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_EditableTileModel>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype
		    ulong local25 = 0
		    snapshotPointer. = local25

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		      = .
		    local10.m_value = boolean
		      = .
		    input.SnapshotArchetypeSize = boolean
		      = .
		    elementPointer2.m_value = boolean

		    [instruction error - managed method being called is null]
		    System.Boolean local29 = boolean == False

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local32 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local34 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local36 = boolean2 == False

		    System.Boolean boolean3 = elementPointer2.Equals()
		    System.Boolean local39 = boolean3 == False

		    if (constant45 != 0)
                goto INSN_1803CA509
            endif

		    INSN_1803CA509:
		    snapshotPointer. = constant48

		    if (local32 == False)
                goto INSN_1803CA51A
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803CA51A:
		      = .
		    snapshotPointer. = currentFrame

		    if (local34 == False)
                goto INSN_1803CA52D
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803CA52D:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local36 == False)
                goto INSN_1803CA540
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803CA540:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local39 == False)
                goto INSN_1803CA552
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803CA552:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local39 == False)
                goto INSN_1803CA58F
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame5
		    currentFrame4.m_value = currentFrame5

		    INSN_1803CA58F:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_140_DynamicCollision(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.DynamicCollision>()
		ulong local7 = 0

		System.Int32 count = chunk.Count
		ulong local9 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_DynamicCollision>()
		    ulong local20 = 0
		      = .
		      = .
		      = .
		    System.Int64 local24 = local9 * 108
		      = .
		    snapshotPointer. = local24
		    elementPointer. = local24
		    snapshotPointer. = local24
		    local9. = local24
		    input.TypeIndexInArchetype = local24
		    chunkAccessors. = local24
		    snapshotPointer. = local24

		    System.Boolean boolean = snapshotPointer.Equals(local20) //(ModifiableFloat other)
		    System.Boolean local27 = boolean == False

		    System.Boolean boolean2 = elementPointer.Equals(local20) //(ModifiableFloat other)
		    System.Boolean local30 = boolean2 == False

		    System.Boolean boolean3 = elementPointer.Equals(local20) //(ModifiableFloat other)
		    System.Boolean local33 = boolean3 == False

		    System.Boolean boolean4 = local9.Equals(local20) //(ModifiableFloat other)
		    System.Boolean local36 = boolean4 == False

		    System.Boolean boolean5 = input.Equals(local20) //(ModifiableFloat other)
		    System.Boolean local39 = boolean5 == False

		    System.Boolean boolean6 = chunkAccessors.Equals()
		    System.Boolean local42 = boolean6 == False

		    System.Boolean boolean7 = chunkAccessors.Equals()
		    System.Boolean local45 = boolean7 == False
		    ulong local46 = 0

		    System.Boolean boolean8 = chunkAccessors.Equals()
		    System.Boolean local48 = boolean8 == False

		    if (local46 == 0)
		    endif
            
		    snapshotPointer. = constant39

		    if (constant38 == 0)
                goto INSN_1803CACB0
            endif
		      = elementPointer2.

		    INSN_1803CACB0:
		      = .
		    snapshotPointer. = constant39

		    if (local33 == False)
                goto INSN_1803CACC2
            endif
		      = elementPointer2.

		    INSN_1803CACC2:
		      = .
		    snapshotPointer. = constant39

		    if (local36 == False)
                goto INSN_1803CACD5
            endif
		      = elementPointer2.

		    INSN_1803CACD5:
		      = .
		    snapshotPointer. = constant39

		    if (local39 == False)
                goto INSN_1803CACE8
            endif
		      = elementPointer2.

		    INSN_1803CACE8:
		      = .
		    snapshotPointer. = constant39

		    if (local42 == False)
                goto INSN_1803CACFB
            endif
		      = elementPointer2.

		    INSN_1803CACFB:
		      = .
		    snapshotPointer. = constant39

		    if (local45 == False)
                goto INSN_1803CAD0E
            endif
		      = elementPointer2.

		    INSN_1803CAD0E:
		      = .
		    snapshotPointer. = constant39

		    if (local48 == False)
                goto INSN_1803CAD20
            endif
		      = elementPointer2.

		    INSN_1803CAD20:
		      = .
		    snapshotPointer. = constant39

		    if (local48 == False)
                goto INSN_1803CAD6A
            endif
		      = local39.
		      = elementPointer2.
		    elementPointer2.m_value = snapshotPointer
		      = local42.

		    INSN_1803CAD6A:
		    local9 += 1
		    local9 += 1
		     += 108
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_141_Door(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Door>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Door>()
		    System.Int64 local25 = local10 * 88
		      = .
		    snapshotPointer. = snapshotPointer
		    elementPointer2.m_value = constant29

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = constant29 == 0

		    System.Boolean boolean = elementPointer2.Equals()
		    System.Boolean local30 = boolean == False

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local30 == False)
                goto INSN_1803CB002
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803CB002:
		      = .
		    snapshotPointer. = currentFrame

		    if (local30 == False)
                goto INSN_1803CB037
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803CB037:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_142_DismantleDestroyData(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.DismantleDestroyData>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_DismantleDestroyData>()
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = snapshotPointer == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant30

		    if (local26 == False)
                goto INSN_1803CB291
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803CB291:
		    local10 += 1
		    local10 += 1
		     += 16
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_143_DestroyAfterDuration(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.DestroyAfterDuration>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_DestroyAfterDuration>()
		    System.Int32 0 = 0
		    snapshotPointer. = constant30

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local28 == False)
                goto INSN_1803CB502
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803CB502:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_144_DeathPvPTimer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.DeathPvPTimer>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_DeathPvPTimer>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local28 == False)
                goto INSN_1803CB75C
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803CB75C:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_145_DayNightCycle(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.DayNightCycle>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_DayNightCycle>()
		    System.Int64 local25 = local10 * 136
		    snapshotPointer. = local10
		    elementPointer.m_value = local10
		    local10.m_value = snapshotPointer
		    input.SnapshotArchetypeSize = snapshotPointer
		    elementPointer2.m_value = snapshotPointer

		    [instruction error - managed method being called is null]
		    System.Boolean local28 = constant29 == 0

		    System.Boolean boolean = elementPointer.Equals()
		    System.Boolean local31 = boolean == False

		    System.Boolean boolean2 = local10.Equals()
		    System.Boolean local34 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local36 = boolean2 == False

		    System.Boolean boolean3 = elementPointer2.Equals()
		    System.Boolean local39 = boolean3 == False

		    System.Boolean boolean4 = elementPointer2.Equals()
		    System.Boolean local42 = boolean4 == False

		    if (snapshotPointer == 0)
		    endif
            
		    snapshotPointer. = constant40

		    if (constant42 == 0)
                goto INSN_1803CBAB2
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803CBAB2:
		      = .
		    snapshotPointer. = currentFrame

		    if (local34 == False)
                goto INSN_1803CBAC6
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803CBAC6:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local36 == False)
                goto INSN_1803CBADA
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803CBADA:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local39 == False)
                goto INSN_1803CBAED
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803CBAED:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local42 == False)
                goto INSN_1803CBB00
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame

		    INSN_1803CBB00:
		      = .
		    snapshotPointer. = currentFrame5

		    if (local42 == False)
                goto INSN_1803CBB40
            endif
		    System.Int32 currentFrame6 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame6
		    currentFrame5.m_value = currentFrame6

		    INSN_1803CBB40:
		    local10 += 1
		    local10 += 1
		     += 136
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_146_Dash(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Dash>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Dash>()
		      = .
		      = .
		    System.Int64 local27 = local6 * 60
		      = .
		    snapshotPointer. = local6
		    snapshotPointer. = constant29
		      = .
		    elementPointer. = constant29
		      = .
		    input.SnapshotArchetypeSize = constant27

		    System.Boolean boolean = snapshotPointer.Equals()
		      = .
		    System.Boolean local30 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local32 = boolean == False

		    System.Boolean boolean2 = ProjectM.Network.SyncFloat3.Equals()
		    System.Boolean local35 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local37 = boolean2 == False

		    if (constant38 == 0)
		    endif
            
		    snapshotPointer. = constant39

		    if (local32 == False)
                goto INSN_1803CBE86
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803CBE86:
		      = .
		    snapshotPointer. = currentFrame

		    if (local35 == False)
                goto INSN_1803CBE98
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803CBE98:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local37 == False)
                goto INSN_1803CBEAA
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803CBEAA:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local37 == False)
                goto INSN_1803CBEE3
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		    currentFrame3.m_value = currentFrame4

		    INSN_1803CBEE3:
		    local6 += 1
		    local6 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_147_CustomizationFeatures(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CustomizationFeatures>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CustomizationFeatures>()
		    ulong local21 = 0
		    snapshotPointer. = snapshotPointer
		    elementPointer2.m_value = snapshotPointer
		    chunkAccessors.SnapshotFrameChangedAccessor = snapshotPointer
		    componentArrayFromIndexInArchetype. = snapshotPointer
		    local10.m_value = snapshotPointer
		    snapshotPointer. = snapshotPointer

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = snapshotPointer == 0

		    System.Boolean boolean = elementPointer2.Equals()
		    System.Boolean local29 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local31 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local33 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local35 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local37 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local39 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local41 = boolean == False

		    if (constant39 == 0)
		    endif
            
		    snapshotPointer. = constant43

		    if (constant42 == 0)
                goto INSN_1803CC265
            endif

		    INSN_1803CC265:
		      = .
		    snapshotPointer. = constant43

		    if (local31 == False)
                goto INSN_1803CC278
            endif

		    INSN_1803CC278:
		      = .
		    snapshotPointer. = constant43

		    if (local33 == False)
                goto INSN_1803CC28B
            endif

		    INSN_1803CC28B:
		      = .
		    snapshotPointer. = constant43

		    if (local35 == False)
                goto INSN_1803CC29E
            endif

		    INSN_1803CC29E:
		      = .
		    snapshotPointer. = constant43

		    if (local37 == False)
                goto INSN_1803CC2B1
            endif

		    INSN_1803CC2B1:
		      = .
		    snapshotPointer. = constant43

		    if (local39 == False)
                goto INSN_1803CC2C4
            endif

		    INSN_1803CC2C4:
		      = .
		    snapshotPointer. = constant43

		    if (local41 == False)
                goto INSN_1803CC2D6
            endif

		    INSN_1803CC2D6:
		      = .
		    snapshotPointer. = constant43

		    if (local41 == False)
                goto INSN_1803CC322
            endif
		    elementPointer2.m_value = local41

		    INSN_1803CC322:
		    local10 += 1
		    local10 += 1
		     += 8
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_148_CryptSelection(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CryptSelection>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CryptSelection>()
		    ulong local21 = 0
		    snapshotPointer. = local5

		    System.Boolean boolean = ProjectM.Network.SyncNetworkId.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local28 == False)
                goto INSN_1803CC59D
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803CC59D:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_149_CreatedTime(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CreatedTime>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CreatedTime>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals(local10) //(Double obj)
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local28 == False)
                goto INSN_1803CC7EE
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803CC7EE:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_150_Controller(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Controller>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Controller>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803CCD49
            endif

		    INSN_1803CCD49:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803CCD7B
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803CCD7B:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_151_CombatMusicListener_Shared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CombatMusicListener_Shared>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CombatMusicListener_Shared>()
		    ulong local21 = 0
		    snapshotPointer. = local10
		    componentArrayFromIndexInArchetype. = local21

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local28 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local28 == False)
                goto INSN_1803CCFF7
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803CCFF7:
		      = .
		    snapshotPointer. = currentFrame

		    if (local28 == False)
                goto INSN_1803CD028
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803CD028:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_152_ClanTeam(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ClanTeam>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ClanTeam>()
		      = .
		      = .
		      = .
		    System.Int64 local26 = local10 * 148
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    snapshotPointer. = constant15
		    input.SnapshotArchetypeSize = constant15
		    input.ComponentFrameChangedIndex = 
		    input. = constant15
		    input. = 
		    snapshotPointer. = constant15
		    snapshotPointer. = 
		    snapshotPointer. = constant15
		    snapshotPointer. = 
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local37 = boolean == False

		    System.Boolean boolean2 = input.Equals()
		    System.Boolean local40 = boolean2 == False

		    System.Boolean boolean3 = input.Equals()
		    System.Boolean local43 = boolean3 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local45 = boolean3 == False

		    if (constant37 == 0)
		    endif
            
		    snapshotPointer. = constant38

		    if (constant40 == 0)
                goto INSN_1803CD43B
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803CD43B:
		      = .
		    snapshotPointer. = currentFrame

		    if (local43 == False)
                goto INSN_1803CD44F
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803CD44F:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local45 == False)
                goto INSN_1803CD462
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803CD462:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local45 == False)
                goto INSN_1803CD49B
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		    currentFrame3.m_value = currentFrame4

		    INSN_1803CD49B:
		    local10 += 1
		    local10 += 1
		     += 148
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_153_ClanRole(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ClanRole>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ClanRole>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local5

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local26 == False)
                goto INSN_1803CD6FB
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803CD6FB:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_154_ClanInviteRequest(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ClanInviteRequest>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ClanInviteRequest>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0
		      = chunk.

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)
		          = chunk.

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		    ulong local29 = 0
		    snapshotPointer. = local29

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1803CD99E
            endif

		    ProjectM.Network.NetworkId item4 = .Item
		    snapshotPointer. = item4

		    INSN_1803CD99E:
		    ulong local32 = 0
		    input.SnapshotArchetypeSize = local32
		      = chunk.

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_1803CD9D6
            endif
		      = chunk.

		    ProjectM.Network.NetworkId item5 = .Item
		    input.SnapshotArchetypeSize = item5

		    INSN_1803CD9D6:

		    System.Boolean boolean4 = snapshotPointer.Equals()
		    System.Boolean local37 = boolean4 == False

		    System.Boolean boolean5 = snapshotPointer.Equals()
		    System.Boolean local40 = boolean5 == False

		    System.Boolean boolean6 = input.Equals()
		    System.Boolean local43 = boolean6 == False

		    if (local37 != False)
                goto INSN_1803CDA30
            endif

		    INSN_1803CDA30:
		    snapshotPointer. = constant52

		    if (local40 == False)
                goto INSN_1803CDA41
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803CDA41:
		      = .
		    snapshotPointer. = currentFrame

		    if (local43 == False)
                goto INSN_1803CDA53
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803CDA53:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local43 == False)
                goto INSN_1803CDA8A
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803CDA8A:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_155_ChunkPortal(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.ChunkPortal>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_ChunkPortal>()
		    System.Int32 0 = 0
		    snapshotPointer. = local5

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = componentArrayFromIndexInArchetype == 0

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local27 == False)
                goto INSN_1803CDD14
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803CDD14:
		    local5 += 1
		    local5 += 1
		     += 36
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_156_CharacterVoiceActivity(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CharacterVoiceActivity>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CharacterVoiceActivity>()
		      = .
		    snapshotPointer. = snapshotPointer
		    elementPointer2.m_value = constant28

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = constant28 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local28 = constant28 == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local28 == False)
                goto INSN_1803CDF8F
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803CDF8F:
		      = .
		    snapshotPointer. = currentFrame

		    if (local28 == False)
                goto INSN_1803CDFC4
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803CDFC4:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_157_CastleWorkstation(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CastleWorkstation>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CastleWorkstation>()
		    System.Int32 0 = 0
		    snapshotPointer. = local5

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local26 == False)
                goto INSN_1803CE241
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803CE241:
		    local5 += 1
		    local5 += 1
		     += 12
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_158_CastleIsland(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CastleIsland>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CastleIsland>()
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = 0
		    ulong local26 = 0
		    input.SnapshotArchetypeSize = local26

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        input.SnapshotArchetypeSize = item3
		    endif
            

		    [instruction error - managed method being called is null]
		    System.Boolean local30 = boolean == False

		    System.Boolean boolean2 = input.Equals()
		    System.Boolean local33 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803CE500
            endif

		    INSN_1803CE500:
		    snapshotPointer. = constant45

		    if (local33 == False)
                goto INSN_1803CE510
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803CE510:
		      = .
		    snapshotPointer. = currentFrame

		    if (local33 == False)
                goto INSN_1803CE542
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803CE542:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_159_CastleRoomConnection(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CastleBuilding.CastleRoomConnection>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CastleRoomConnection>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803CE7D9
            endif

		    INSN_1803CE7D9:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803CE80B
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803CE80B:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_160_CastleRoom(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CastleBuilding.CastleRoom>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CastleRoom>()
		    ulong local21 = 0
		    snapshotPointer. = local10
		    componentArrayFromIndexInArchetype. = local21

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local28 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local28 == False)
                goto INSN_1803CEE17
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803CEE17:
		      = .
		    snapshotPointer. = currentFrame

		    if (local28 == False)
                goto INSN_1803CEE48
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803CEE48:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_161_CastleRoofOrnaments(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CastleBuilding.CastleRoofOrnaments>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CastleRoofOrnaments>()
		      = .
		    ulong local25 = 0
		    System.Int32 0 = 0
		    snapshotPointer. = local25
		      = chunk.

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)
		          = chunk.

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		    ulong local29 = 0
		    snapshotPointer. = local29

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1803CF0F6
            endif

		    ProjectM.Network.NetworkId item4 = .Item
		    snapshotPointer. = item4

		    INSN_1803CF0F6:
		    ulong local32 = 0
		    snapshotPointer. = local32
		      = chunk.

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_1803CF12A
            endif
		      = chunk.

		    ProjectM.Network.NetworkId item5 = .Item
		    snapshotPointer. = item5

		    INSN_1803CF12A:
		    ulong local35 = 0
		    input.SnapshotArchetypeSize = local35
		      = chunk.

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)
                goto INSN_1803CF162
            endif
		      = chunk.

		    ProjectM.Network.NetworkId item6 = .Item
		    input.SnapshotArchetypeSize = item6

		    INSN_1803CF162:

		    System.Boolean boolean5 = snapshotPointer.Equals()
		    System.Boolean local40 = boolean5 == False

		    System.Boolean boolean6 = snapshotPointer.Equals()
		    System.Boolean local43 = boolean6 == False

		    System.Boolean boolean7 = snapshotPointer.Equals()
		    System.Boolean local46 = boolean7 == False

		    System.Boolean boolean8 = input.Equals()
		    System.Boolean local49 = boolean8 == False

		    if (local40 != False)
                goto INSN_1803CF1D7
            endif

		    INSN_1803CF1D7:
		    snapshotPointer. = constant57

		    if (constant56 == 0)
                goto INSN_1803CF1EF
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803CF1EF:
		      = .
		    snapshotPointer. = currentFrame

		    if (local46 == False)
                goto INSN_1803CF202
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803CF202:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local49 == False)
                goto INSN_1803CF214
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803CF214:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local49 == False)
                goto INSN_1803CF24D
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		    currentFrame3.m_value = currentFrame4

		    INSN_1803CF24D:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_162_CastleHeartConnection(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CastleBuilding.CastleHeartConnection>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CastleHeartConnection>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803CF4E9
            endif

		    INSN_1803CF4E9:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803CF51B
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803CF51B:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_163_CastleHeart(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CastleBuilding.CastleHeart>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CastleHeart>()
		    System.Int32 0 = 0
		    snapshotPointer. = constant30
		      = .
		    elementPointer.m_value = 0

		    System.Boolean boolean = snapshotPointer.Equals(0) //(Double obj)
		    System.Boolean local28 = boolean == False

		    System.Boolean boolean2 = elementPointer.Equals(0) //(Double obj)
		    System.Boolean local31 = boolean2 == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local31 == False)
                goto INSN_1803CF7AF
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803CF7AF:
		      = .
		    snapshotPointer. = currentFrame

		    if (local31 == False)
                goto INSN_1803CF7DE
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803CF7DE:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_164_CastleFloorRoof(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CastleBuilding.CastleFloorRoof>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CastleFloorRoof>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803CFA69
            endif

		    INSN_1803CFA69:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803CFA9B
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803CFA9B:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_167_CastleAreaConnection(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CastleBuilding.CastleAreaConnection>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CastleAreaConnection>()
		      = .
		    snapshotPointer. = local10
		    ulong local26 = 0
		    elementPointer2.m_value = local26

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        elementPointer2.m_value = item3
		    endif
            
		      = .
		    local10. = boolean
		      = .
		    input.SnapshotArchetypeSize = boolean

		    [instruction error - managed method being called is null]
		    System.Boolean local30 = boolean == False

		    System.Boolean boolean2 = elementPointer2.Equals()
		    System.Boolean local33 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local36 = constant41 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local38 = constant41 == 0

		    if (local30 != False)
                goto INSN_1803D03FD
            endif

		    INSN_1803D03FD:
		    snapshotPointer. = constant48

		    if (local33 == False)
                goto INSN_1803D040E
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D040E:
		      = .
		    snapshotPointer. = currentFrame

		    if (local36 == False)
                goto INSN_1803D0421
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D0421:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local38 == False)
                goto INSN_1803D0433
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803D0433:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local38 == False)
                goto INSN_1803D046E
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		    currentFrame3.m_value = currentFrame4

		    INSN_1803D046E:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_168_CanFly(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.CanFly>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_CanFly>()
		      = .
		    System.Int64 local25 = local10 * 60
		    snapshotPointer. = local10
		    elementPointer2. = local10
		    snapshotPointer. = local10

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local30 = boolean == False

		    System.Boolean boolean2 = elementPointer2.Equals()
		    System.Boolean local34 = boolean2 == False

		    System.Boolean boolean3 = elementPointer2.Equals()
		    System.Boolean local37 = boolean3 == False

		    if (constant37 == 0)
		    endif
            
		    snapshotPointer. = constant38

		    if (local34 == False)
                goto INSN_1803D0783
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D0783:
		      = .
		    snapshotPointer. = currentFrame

		    if (local37 == False)
                goto INSN_1803D0796
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D0796:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local37 == False)
                goto INSN_1803D07CD
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803D07CD:
		    local10 += 1
		    local10 += 1
		     += 60
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_169_BurnContainer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.BurnContainer>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_BurnContainer>()
		    ulong local21 = 0
		    snapshotPointer. = local10
		    componentArrayFromIndexInArchetype. = local21

		    [instruction error - managed method being called is null]
		    System.Boolean local27 = componentArrayFromIndexInArchetype == 0

		    System.Boolean boolean = componentArrayFromIndexInArchetype.Equals()
		    System.Boolean local30 = boolean == False

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local30 == False)
                goto INSN_1803D0A4B
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D0A4B:
		      = .
		    snapshotPointer. = currentFrame

		    if (local30 == False)
                goto INSN_1803D0A79
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803D0A79:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_170_Buff(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Buff>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Buff>()
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = local10
		      = .
		    local10.m_value = componentArrayFromIndexInArchetype
		    ulong local26 = 0
		    input.SnapshotArchetypeSize = local26

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        input.SnapshotArchetypeSize = item3
		    endif
            

		    [instruction error - managed method being called is null]
		    System.Boolean local30 = boolean == False

		    System.Boolean boolean2 = local10.Equals()
		    System.Boolean local33 = boolean2 == False

		    System.Boolean boolean3 = input.Equals()
		    System.Boolean local36 = boolean3 == False

		    if (local30 != False)
                goto INSN_1803D1069
            endif

		    INSN_1803D1069:
		    snapshotPointer. = constant45

		    if (local33 == False)
                goto INSN_1803D107A
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D107A:
		      = .
		    snapshotPointer. = currentFrame

		    if (local36 == False)
                goto INSN_1803D108C
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D108C:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local36 == False)
                goto INSN_1803D10C3
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803D10C3:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_171_Bonfire(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Bonfire>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Bonfire>()
		    System.Int64 local25 = local10 * 44
		    snapshotPointer. = constant29
		      = .
		    input.SnapshotArchetypeSize = local25

		    [instruction error - managed method being called is null]
		    System.Boolean local28 = snapshotPointer == 0

		    System.Boolean boolean = input.Equals()
		    System.Boolean local31 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local31 == False)
                goto INSN_1803D1334
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D1334:
		      = .
		    snapshotPointer. = currentFrame

		    if (local31 == False)
                goto INSN_1803D1369
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803D1369:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_173_BloodConsumeSource(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.BloodConsumeSource>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_BloodConsumeSource>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = local10
		    elementPointer.m_value = constant29
		      = .
		    input.SnapshotArchetypeSize = constant29

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local27 = boolean == False

		    System.Boolean boolean2 = elementPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local32 = boolean2 == False

		    if (local27 == False)
		    endif
            
		    snapshotPointer. = constant35

		    if (local30 == False)
                goto INSN_1803D18BC
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D18BC:
		      = .
		    snapshotPointer. = currentFrame

		    if (local32 == False)
                goto INSN_1803D18CF
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D18CF:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local32 == False)
                goto INSN_1803D1906
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803D1906:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_174_BloodBuff(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.BloodBuff>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_BloodBuff>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local26 == False)
                goto INSN_1803D1B59
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803D1B59:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_175_Blood(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.Blood>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_Blood>()
		      = .
		    System.Int64 local25 = local10 * 88
		    snapshotPointer. = local10
		    elementPointer. = snapshotPointer
		    local10.m_value = snapshotPointer
		    snapshotPointer. = snapshotPointer
		    snapshotPointer. = snapshotPointer

		    [instruction error - managed method being called is null]
		    System.Boolean local28 = snapshotPointer == 0

		    System.Boolean boolean = elementPointer.Equals()
		    System.Boolean local32 = boolean == False

		    System.Boolean boolean2 = local10.Equals()
		    System.Boolean local35 = boolean2 == False

		    System.Boolean boolean3 = local10.Equals()
		    System.Boolean local38 = boolean3 == False

		    System.Boolean boolean4 = local10.Equals()
		    System.Boolean local41 = boolean4 == False

		    if (constant39 == 0)
		    endif
            
		    snapshotPointer. = constant40

		    if (constant42 == 0)
                goto INSN_1803D1E87
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D1E87:
		      = .
		    snapshotPointer. = currentFrame

		    if (local35 == False)
                goto INSN_1803D1E9B
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D1E9B:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local38 == False)
                goto INSN_1803D1EB0
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803D1EB0:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local41 == False)
                goto INSN_1803D1EC4
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803D1EC4:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local41 == False)
                goto INSN_1803D1F02
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame5
		    currentFrame4.m_value = currentFrame5

		    INSN_1803D1F02:
		    local10 += 1
		    local10 += 1
		     += 88
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_177_AiMove_Shared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AiMove_Shared>()

		System.Int32 count = chunk.Count
		ulong local11 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AiMove_Shared>()
		      = .
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = componentArrayFromIndexInArchetype
		    local11.m_value = constant30
		      = .
		    input.SnapshotArchetypeSize = constant30
		      = .
		    elementPointer2.m_value = constant30

		    [instruction error - managed method being called is null]
		    System.Boolean local28 = constant30 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local30 = constant30 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local32 = constant30 == 0

		    [instruction error - managed method being called is null]
		    System.Boolean local34 = constant30 == 0

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant38

		    if (constant40 == 0)
                goto INSN_1803D251D
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D251D:
		      = .
		    snapshotPointer. = currentFrame

		    if (local32 == False)
                goto INSN_1803D2530
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D2530:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local34 == False)
                goto INSN_1803D2542
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803D2542:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local34 == False)
                goto INSN_1803D257C
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		    currentFrame3.m_value = currentFrame4

		    INSN_1803D257C:
		    local11 += 1
		    local11 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_178_AggroConsumer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AggroConsumer>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AggroConsumer>()
		    System.Int64 local25 = local5 * 76
		      = .
		    snapshotPointer. = local5
		    ulong local27 = 0
		    elementPointer2.m_value = local27

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        elementPointer2.m_value = item3
		    endif
            
		    ulong local30 = 0
		    input.SnapshotArchetypeSize = local30
		      = .

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1803D2859
            endif
		      = .

		    ProjectM.Network.NetworkId item4 = .Item
		    input.SnapshotArchetypeSize = item4

		    INSN_1803D2859:
		      = .
		    snapshotPointer. = item4

		    [instruction error - managed method being called is null]
		    System.Boolean local35 = constant41 == 0

		    System.Boolean boolean3 = elementPointer2.Equals()
		    System.Boolean local38 = boolean3 == False

		    System.Boolean boolean4 = input.Equals()
		      = .
		    System.Boolean local41 = boolean4 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local43 = boolean4 == False

		    if (local35 != False)
                goto INSN_1803D28F1
            endif

		    INSN_1803D28F1:
		    snapshotPointer. = constant53

		    if (local38 == False)
                goto INSN_1803D2902
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D2902:
		      = .
		    snapshotPointer. = currentFrame

		    if (local41 == False)
                goto INSN_1803D2915
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D2915:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local43 == False)
                goto INSN_1803D2927
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803D2927:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local43 == False)
                goto INSN_1803D2963
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame4
		    currentFrame3.m_value = currentFrame4

		    INSN_1803D2963:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_181_AchievementOwner(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AchievementOwner>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AchievementOwner>()
		    ulong local25 = 0
		    snapshotPointer. = local25

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803D3542
            endif

		    INSN_1803D3542:
		    snapshotPointer. = constant41

		    if (local30 == False)
                goto INSN_1803D3574
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803D3574:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_183_AbsorbBuff(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbsorbBuff>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbsorbBuff>()
		    System.Int32 0 = 0
		    snapshotPointer. = constant30

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local28 == False)
                goto INSN_1803D3A84
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803D3A84:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_184_AbilityTarget(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbilityTarget>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityTarget>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803D3D19
            endif

		    INSN_1803D3D19:
		    snapshotPointer. = constant43

		    if (local30 == False)
                goto INSN_1803D3D4B
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803D3D4B:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_186_AbilityState(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbilityState>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityState>()
		    ulong local25 = 0
		    snapshotPointer. = local25

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local30 = boolean2 == False

		    if (local30 != False)
                goto INSN_1803D42F2
            endif

		    INSN_1803D42F2:
		    snapshotPointer. = constant41

		    if (local30 == False)
                goto INSN_1803D4324
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame

		    INSN_1803D4324:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_187_AbilityOwner(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbilityOwner>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityOwner>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0
		      = chunk.

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)
		          = chunk.

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		    ulong local29 = 0
		    snapshotPointer. = local29

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1803D45CD
            endif

		    ProjectM.Network.NetworkId item4 = .Item
		    snapshotPointer. = item4

		    INSN_1803D45CD:

		    System.Boolean boolean3 = snapshotPointer.Equals()
		    System.Boolean local34 = boolean3 == False

		    System.Boolean boolean4 = snapshotPointer.Equals()
		    System.Boolean local37 = boolean4 == False

		    if (local34 != False)
                goto INSN_1803D4612
            endif

		    INSN_1803D4612:
		    snapshotPointer. = constant47

		    if (local37 == False)
                goto INSN_1803D4623
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D4623:
		      = .
		    snapshotPointer. = currentFrame

		    if (local37 == False)
                goto INSN_1803D4658
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803D4658:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_188_AbilityGroupState(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbilityGroupState>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityGroupState>()
		    ulong local25 = 0
		    snapshotPointer. = local25
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		      = .
		    local10.m_value = boolean
		      = .
		    input.SnapshotArchetypeSize = boolean

		    System.Boolean boolean2 = snapshotPointer.Equals()
		    System.Boolean local31 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local33 = boolean2 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local35 = boolean2 == False

		    if (local31 != False)
                goto INSN_1803D4937
            endif

		    INSN_1803D4937:
		    snapshotPointer. = constant46

		    if (local33 == False)
                goto INSN_1803D4948
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D4948:
		      = .
		    snapshotPointer. = currentFrame

		    if (local35 == False)
                goto INSN_1803D495A
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D495A:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local35 == False)
                goto INSN_1803D4992
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame3
		    currentFrame2.m_value = currentFrame3

		    INSN_1803D4992:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_190_AbilityGroupSlot(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbilityGroupSlot>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityGroupSlot>()
		    ulong local25 = 0
		      = .
		    snapshotPointer. = local25
		    System.Int64 local27 = local10 * 56

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        ProjectM.Network.NetworkId item3 = .Item
		        snapshotPointer. = item3
		    endif
            
		      = .
		    snapshotPointer. = boolean
		    ulong local30 = 0
		    elementPointer2.m_value = local30
		      = .

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1803D528C
            endif
		      = .

		    ProjectM.Network.NetworkId item4 = .Item
		    elementPointer2.m_value = item4

		    INSN_1803D528C:
		      = .
		    snapshotPointer. = item4
		    ulong local33 = 0
		    input.SnapshotArchetypeSize = local33
		      = .

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_1803D52CB
            endif
		      = .

		    ProjectM.Network.NetworkId item5 = .Item
		    input.SnapshotArchetypeSize = item5

		    INSN_1803D52CB:

		    System.Boolean boolean4 = snapshotPointer.Equals()
		    System.Boolean local38 = boolean4 == False

		    System.Boolean boolean5 = snapshotPointer.Equals()
		    System.Boolean local42 = boolean5 == False

		    System.Boolean boolean6 = elementPointer2.Equals()
		    System.Boolean local45 = boolean6 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local47 = boolean6 == False

		    System.Boolean boolean7 = input.Equals()
		    System.Boolean local50 = boolean7 == False

		    if (local38 != False)
                goto INSN_1803D536E
            endif

		    INSN_1803D536E:
		    snapshotPointer. = constant57

		    if (constant56 == 0)
                goto INSN_1803D5386
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D5386:
		      = .
		    snapshotPointer. = currentFrame

		    if (local45 == False)
                goto INSN_1803D5399
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D5399:
		      = .
		    snapshotPointer. = currentFrame2

		    if (local47 == False)
                goto INSN_1803D53AC
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803D53AC:
		      = .
		    snapshotPointer. = currentFrame3

		    if (local50 == False)
                goto INSN_1803D53BE
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803D53BE:
		      = .
		    snapshotPointer. = currentFrame4

		    if (local50 == False)
                goto INSN_1803D53FC
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame5
		    currentFrame4.m_value = currentFrame5

		    INSN_1803D53FC:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_191_AbilityGroupComboState(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbilityGroupComboState>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityGroupComboState>()
		    System.Int32 componentFieldsFrameChangedIndex = input.ComponentFieldsFrameChangedIndex
		    snapshotPointer. = local10

		    [instruction error - managed method being called is null]
		    System.Boolean local26 = componentArrayFromIndexInArchetype == 0

		    if (local26 == False)
		    endif
            
		    snapshotPointer. = constant31

		    if (local26 == False)
                goto INSN_1803D5648
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803D5648:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_192_AbilityCooldownState(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbilityCooldownState>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityCooldownState>()
		    ulong local21 = 0
		    snapshotPointer. = constant28
		      = .
		    elementPointer.m_value = local21

		    System.Boolean boolean = snapshotPointer.Equals(local21) //(Double obj)
		    System.Boolean local28 = boolean == False

		    System.Boolean boolean2 = elementPointer.Equals()
		    System.Boolean local31 = boolean2 == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local31 == False)
                goto INSN_1803D58C7
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D58C7:
		      = .
		    snapshotPointer. = currentFrame

		    if (local31 == False)
                goto INSN_1803D58F6
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803D58F6:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_193_AbilityCooldownData(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbilityCooldownData>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityCooldownData>()
		    System.Int32 0 = 0
		    snapshotPointer. = constant30

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local28 == False)
                goto INSN_1803D5B64
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803D5B64:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_194_AbilityChargesState(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbilityChargesState>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityChargesState>()
		    ulong local21 = 0
		    snapshotPointer. = local10
		    componentArrayFromIndexInArchetype. = local21

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local30 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant32

		    if (local30 == False)
                goto INSN_1803D5DED
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D5DED:
		      = .
		    snapshotPointer. = currentFrame

		    if (local30 == False)
                goto INSN_1803D5E1B
            endif
		    System.Int32 componentFrameChangedIndex = input.ComponentFrameChangedIndex
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    componentFrameChangedIndex.m_value = currentFrame2

		    INSN_1803D5E1B:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_195_AbilityChargesData(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbilityChargesData>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityChargesData>()
		    System.Int32 0 = 0
		      = .
		    snapshotPointer. = local10
		    input.SnapshotArchetypeSize = constant30

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    [instruction error - managed method being called is null]
		    System.Boolean local30 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant34

		    if (local30 == False)
                goto INSN_1803D60AD
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D60AD:
		      = .
		    snapshotPointer. = currentFrame

		    if (local30 == False)
                goto INSN_1803D60E2
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame
		    elementPointer2.m_value = currentFrame2
		    currentFrame.m_value = currentFrame2

		    INSN_1803D60E2:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_196_AbilityCastTimeData(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbilityCastTimeData>()

		System.Int32 count = chunk.Count
		ulong local10 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityCastTimeData>()
		    System.Int32 0 = 0
		    snapshotPointer. = constant30

		    System.Boolean boolean = snapshotPointer.Equals()
		    System.Boolean local28 = boolean == False

		    if (local28 == False)
		    endif
            
		    snapshotPointer. = constant33

		    if (local28 == False)
                goto INSN_1803D6353
            endif
		    System.Int32 currentFrame = this.CurrentFrame
		    elementPointer2.m_value = currentFrame
		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> lastFrameChangedArray = chunkAccessors.LastFrameChangedArray
		    lastFrameChangedArray.m_Buffer = currentFrame

		    INSN_1803D6353:
		    local10 += 1
		    local10 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_197_AbilityBar_Shared(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Network.NetSnapshot> snapshotType = this.SnapshotType
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Network.NetSnapshot> bufferAccessor = .GetBufferAccessor<ProjectM.Network.NetSnapshot>()

		T* componentArrayFromIndexInArchetype = UnsafeChunkUtility.GetComponentArrayFromIndexInArchetype<ProjectM.AbilityBar_Shared>()
		ulong local8 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Byte* elementPointer2 = Unity.Entities.BufferHeader.GetElementPointer()

		    T* snapshotPointer = ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob.GetSnapshotPointer<ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/Snapshot_AbilityBar_Shared>()
		    ulong local20 = 0
		      = .
		      = .
		      = .
		      = .
		      = .
		    System.Int64 local24 = local5 * 168
		      = .
		      = .
		    snapshotPointer. = local5
		    ulong local25 = 0
		    local5.m_value = local25
		      = .

		    System.Boolean boolean = .HasComponent(local20) //(Entity entity)

		    if (boolean != False)
		          = .

		        ProjectM.Network.NetworkId item3 = .Item
		        local5.m_value = item3
		    endif
            
		    ulong local28 = 0
		    local5.m_value = local28

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1803D666D
            endif

		    ProjectM.Network.NetworkId item4 = .Item
		    local5.m_value = item4

		    INSN_1803D666D:
		      = .
		    this.GetNetworkId = item4
		      = .
		    snapshotPointer. = item4
		      = .
		    snapshotPointer. = item4
		      = .
		    snapshotPointer. = item4
		      = .
		    snapshotPointer. = item4
		      = .
		    snapshotPointer. = item4
		      = .
		    snapshotPointer. = item4
		    ulong local32 = 0
		    local5.m_value = local32
		      = .

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_1803D6729
            endif
		      = .

		    ProjectM.Network.NetworkId item5 = .Item
		    local5.m_value = item5

		    INSN_1803D6729:
		      = .
		    elementPointer.m_value = item5
		      = .
		    local5.m_value = item5
		      = .
		    input.TypeIndexInArchetype = item5
		      = .
		    componentArrayFromIndexInArchetype. = item5
		      = .
		    snapshotPointer. = item5

		    System.Boolean boolean4 = .Equals()
		    System.Boolean local37 = boolean4 == False

		    System.Boolean boolean5 = .Equals()
		    System.Boolean local40 = boolean5 == False

		    System.Boolean boolean6 = local5.Equals()
		    System.Boolean local43 = boolean6 == False

		    System.Boolean boolean7 = local31.Equals()
		    System.Boolean local46 = boolean7 == False

		    System.Boolean boolean8 = local31.Equals()
		    System.Boolean local49 = boolean8 == False

		    System.Boolean boolean9 = local31.Equals()
		    System.Boolean local52 = boolean9 == False

		    System.Boolean boolean10 = local31.Equals()
		    System.Boolean local55 = boolean10 == False
		      = boolean10.

		    [instruction error - managed method being called is null]
		    System.Boolean local57 = boolean10 == False

		    System.Boolean boolean11 = .Equals()
		    System.Boolean local60 = boolean11 == False

		    System.Boolean boolean12 = .Equals()
		    System.Boolean local63 = boolean12 == False

		    System.Boolean boolean13 = .Equals()
		    System.Boolean local66 = boolean13 == False

		    [instruction error - managed method being called is null]
		    System.Boolean local68 = boolean13 == False

		    System.Boolean boolean14 = local5.Equals()
		    System.Boolean local71 = boolean14 == False

		    System.Boolean boolean15 = input.Equals()
		    System.Boolean local74 = boolean15 == False

		    System.Boolean boolean16 = componentArrayFromIndexInArchetype.Equals()
		    System.Boolean local77 = boolean16 == False

		    System.Boolean boolean17 = snapshotPointer.Equals()
		    System.Boolean local80 = boolean17 == False

		    if (constant64 != 0)
                goto INSN_1803D6977
            endif

		    INSN_1803D6977:
		    snapshotPointer. = constant68

		    if ( == 0)
                goto INSN_1803D698D
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    INSN_1803D698D:
		      = .
		    snapshotPointer. = currentFrame

		    if (constant69 == 0)
                goto INSN_1803D69AB
            endif
		    System.Int32 currentFrame2 = this.CurrentFrame

		    INSN_1803D69AB:
		      = .
		    snapshotPointer. = currentFrame2

		    if (constant71 == 0)
                goto INSN_1803D69C9
            endif
		    System.Int32 currentFrame3 = this.CurrentFrame

		    INSN_1803D69C9:
		      = .
		    snapshotPointer. = currentFrame3

		    if (constant73 == 0)
                goto INSN_1803D69E7
            endif
		    System.Int32 currentFrame4 = this.CurrentFrame

		    INSN_1803D69E7:
		      = .
		    snapshotPointer. = currentFrame4

		    if (constant75 == 0)
                goto INSN_1803D6A05
            endif
		    System.Int32 currentFrame5 = this.CurrentFrame

		    INSN_1803D6A05:
		      = .
		    snapshotPointer. = currentFrame5

		    if (constant77 == 0)
                goto INSN_1803D6A21
            endif
		    System.Int32 currentFrame6 = this.CurrentFrame

		    INSN_1803D6A21:
		      = .
		    snapshotPointer. = currentFrame6

		    if (constant79 == 0)
                goto INSN_1803D6A3E
            endif
		    System.Int32 currentFrame7 = this.CurrentFrame

		    INSN_1803D6A3E:
		      = .
		    snapshotPointer. = currentFrame7

		    if (constant81 == 0)
                goto INSN_1803D6A5B
            endif
		    System.Int32 currentFrame8 = this.CurrentFrame

		    INSN_1803D6A5B:
		      = .
		    snapshotPointer. = currentFrame8

		    if (constant83 == 0)
                goto INSN_1803D6A79
            endif
		    System.Int32 currentFrame9 = this.CurrentFrame

		    INSN_1803D6A79:
		      = .
		    snapshotPointer. = currentFrame9

		    if (constant85 == 0)
                goto INSN_1803D6A97
            endif
		    System.Int32 currentFrame10 = this.CurrentFrame

		    INSN_1803D6A97:
		      = .
		    snapshotPointer. = currentFrame10

		    if ( == 0)
                goto INSN_1803D6AB1
            endif
		    System.Int32 currentFrame11 = this.CurrentFrame

		    INSN_1803D6AB1:
		      = .
		    snapshotPointer. = currentFrame11

		    if ( == 0)
                goto INSN_1803D6ACB
            endif
		    System.Int32 currentFrame12 = this.CurrentFrame

		    INSN_1803D6ACB:
		      = .
		    snapshotPointer. = currentFrame12
		    System.Int32 currentFrame13 = this.CurrentFrame
		      = .
		    snapshotPointer. = currentFrame13
		    System.Int32 currentFrame14 = this.CurrentFrame
		      = .
		    snapshotPointer. = currentFrame14

		    if (local80 == False)
                goto INSN_1803D6B1A
            endif
		    System.Int32 currentFrame15 = this.CurrentFrame

		    INSN_1803D6B1A:
		      = .
		    snapshotPointer. = currentFrame15

		    if (local80 == False)
                goto INSN_1803D6B86
            endif
		    System.Int32 currentFrame16 = this.CurrentFrame
		      = currentFrame15.
		    currentFrame15.m_value = currentFrame16

		    INSN_1803D6B86:
		    local5 += 1
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_15_UserMapZoneElement(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		ulong local4 = 0
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local16 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    [instruction error - managed method being called is null]
		    ulong local20 = 0

		    System.Int32 bufferLength = chunk.GetBufferLength(local16) //(Int32 index)

		    if (local8 != bufferLength)

		        chunk.ResizeUninitialized(local16, local8) //(Int32 index, Int32 length)
		        System.Int64 local24 = 1
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local26 = 0

		    if ( <= local26)
                goto INSN_1803CEB56
            endif
		    bufferLength += 12
		    System.Int64 local27 = local26 * 28
		    local27 += count
		      = local8.

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_1803CEA6B
            endif

		    ProjectM.Network.NetworkId item = .Item

		    INSN_1803CEA6B:
		      = local8.
		      = local8.
		    System.Int32 0 = 0
		      = bufferLength.

		    [instruction error - managed method being called is null]
		      = bufferLength.

		    System.Boolean boolean2 = .Equals()

		    [instruction error - managed method being called is null]
		      = bufferLength.

		    [instruction error - managed method being called is null]
		    System.Int64 local37 = 1
		    local26 += 1
		    bufferLength. = constant9
		    bufferLength += 24

		    INSN_1803CEB56:

		    if (local37 == 0)
                goto INSN_1803CEB9F
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = local37.Item
		    ulong local39 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		      = boolean2.
		    //UNKNOWN CLASS OFFSET READ HERE
		    elementPointer.m_value = local39
		      = local26.

		    INSN_1803CEB9F:
		     += 4
		    local16 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_17_UnlockedVBlood(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803D2FDC
            endif
		    count -= bufferLength

		    [instruction error - managed method being called is null]
		    System.Int64 local31 = 1
		    bufferLength.m_value = bufferLength
		    local29 += 1
		    bufferLength += 4

		    INSN_1803D2FDC:

		    if (local31 == 0)
                goto INSN_1803D302F
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local33 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local33
		    elementPointer.m_value = local33

		    INSN_1803D302F:
		    local17 += 1
		    local21 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_18_UnlockedWaypointElement(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803D4F3F
            endif
		    ulong local30 = 0
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_1803D4EE2
            endif

		    ProjectM.Network.NetworkId item = .Item

		    INSN_1803D4EE2:
		    item += bufferLength

		    System.Boolean boolean2 = .Equals()
		    System.Int64 local35 = 1
		    bufferLength.m_value = item
		    local29 += 1
		    bufferLength += 8

		    INSN_1803D4F3F:

		    if (local35 == 0)
                goto INSN_1803D4F8A
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local37 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local37
		    local21.m_value = local37

		    INSN_1803D4F8A:
		    local21 += 4
		    local17 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_30_TeamAllies(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803DA21F
            endif
		    ulong local30 = 0
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_1803DA1C2
            endif

		    ProjectM.Network.NetworkId item = .Item

		    INSN_1803DA1C2:
		    item += bufferLength

		    System.Boolean boolean2 = .Equals()
		    System.Int64 local35 = 1
		    bufferLength.m_value = item
		    local29 += 1
		    bufferLength += 8

		    INSN_1803DA21F:

		    if (local35 == 0)
                goto INSN_1803DA26A
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local37 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local37
		    local21.m_value = local37

		    INSN_1803DA26A:
		    local21 += 4
		    local17 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_44_SpawnedUnitsBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803DD5BF
            endif
		    ulong local30 = 0
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_1803DD562
            endif

		    ProjectM.Network.NetworkId item = .Item

		    INSN_1803DD562:
		    item += bufferLength

		    System.Boolean boolean2 = .Equals()
		    System.Int64 local35 = 1
		    bufferLength.m_value = item
		    local29 += 1
		    bufferLength += 8

		    INSN_1803DD5BF:

		    if (local35 == 0)
                goto INSN_1803DD60A
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local37 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local37
		    local21.m_value = local37

		    INSN_1803DD60A:
		    local21 += 4
		    local17 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_58_Restricted_InventoryBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		ulong local5 = 0
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()

		System.Int32 count = chunk.Count

		if (count > 0)

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = chunk.GetBufferLength(local5) //(Int32 index)

		    if (local5 != bufferLength)

		        chunk.ResizeUninitialized(local5, local5) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local23 = 0

		    if ( <= local23)
                goto INSN_1803E0E5A
            endif
		    count -= bufferLength
		    local23 += local23
		      = local5.

		    [instruction error - managed method being called is null]
		    System.Int64 local25 = 1

		    [instruction error - managed method being called is null]
		    System.Int64 local27 = 1
		    local23 += 1
		    local5. = constant7
		    local5 += 16

		    INSN_1803E0E5A:

		    if (local27 == 0)
                goto INSN_1803E0E9F
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = local25.Item
		    ulong local29 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    elementPointer.m_value = local29
		      = local23.
		    count.m_value = local29

		    INSN_1803E0E9F:
		    count += 4
		    local5 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_59_RespawnPointOwnerBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local16 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = chunk.GetBufferLength(local16) //(Int32 index)

		    if (local8 != bufferLength)

		        chunk.ResizeUninitialized(local16, local8) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local26 = 0

		    if ( <= local26)
                goto INSN_1803E115A
            endif
		    ulong local27 = 0
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_1803E10DC
            endif

		    ProjectM.Network.NetworkId item = .Item

		    INSN_1803E10DC:
		      = this.
		    local26 += bufferLength

		    System.Boolean boolean2 = .Equals()
		    System.Int64 local32 = 1
		    System.Int32 8 = 8

		    System.Boolean boolean3 = ProjectM.Network.SyncNetworkId.Equals()
		    System.Int64 local35 = 1
		    local26 += 1
		    count.m_value = constant9
		    count += 16

		    INSN_1803E115A:

		    if (local35 == 0)
                goto INSN_1803E11A3
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = local32.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    System.Int32 currentFrame = this.CurrentFrame
		    //UNKNOWN CLASS OFFSET READ HERE
		    elementPointer.m_value = currentFrame
		      = bufferLength.
		    local26.m_value = currentFrame

		    INSN_1803E11A3:
		    local26 += 4
		    local16 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_63_ResearchBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion
		ulong local5 = 0

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local5) //(Int32 index)

		    if (local5 != bufferLength)

		        .ResizeUninitialized(local5, local5) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local24 = 0

		    if ( <= local24)
                goto INSN_1803E1EF7
            endif
		    count -= bufferLength
		      = local5.

		    [instruction error - managed method being called is null]
		    System.Int64 local26 = 1

		    [instruction error - managed method being called is null]
		    System.Int64 local28 = 1
		    local5. = bufferLength
		    local24 += 1
		    local5 += 8

		    INSN_1803E1EF7:

		    if (local28 == 0)
                goto INSN_1803E1F4A
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local30 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local30
		    elementPointer.m_value = local30

		    INSN_1803E1F4A:
		    local5 += 1
		    local5 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_64_RefinementstationRecipesBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion
		ulong local5 = 0

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local5) //(Int32 index)

		    if (local5 != bufferLength)

		        .ResizeUninitialized(local5, local5) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local24 = 0

		    if ( <= local24)
                goto INSN_1803E2197
            endif
		    count -= bufferLength
		      = local5.

		    [instruction error - managed method being called is null]
		    System.Int64 local26 = 1

		    [instruction error - managed method being called is null]
		    System.Int64 local28 = 1
		    local5. = bufferLength
		    local24 += 1
		    local5 += 8

		    INSN_1803E2197:

		    if (local28 == 0)
                goto INSN_1803E21EA
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local30 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local30
		    elementPointer.m_value = local30

		    INSN_1803E21EA:
		    local5 += 1
		    local5 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_66_QueuedWorkstationCraftAction(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local16 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local19 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = chunk.GetBufferLength(local16) //(Int32 index)

		    if (local8 != bufferLength)

		        chunk.ResizeUninitialized(local16, local8) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local27 = 0

		    if ( <= local27)
                goto INSN_1803E28CB
            endif
		    System.Int64 local28 = local27 * 28
		    local28 += count
		      = local19.
		      = local19.
		    System.Int32 0 = 0

		    System.Boolean boolean = local28.Equals()
		      = bufferLength.

		    [instruction error - managed method being called is null]
		      = boolean.

		    [instruction error - managed method being called is null]
		    System.Int64 local33 = 1
		    local27 += 1
		    boolean. = boolean
		    local19 += 28

		    INSN_1803E28CB:

		    if (local33 == 0)
                goto INSN_1803E2910
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = local33.Item
		    ulong local35 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    elementPointer.m_value = local35
		      = local27.
		    local19.m_value = local35

		    INSN_1803E2910:
		    local19 += 4
		    local16 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_67_PylonstationUpgradesBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803E2B3C
            endif
		    count -= bufferLength

		    [instruction error - managed method being called is null]
		    System.Int64 local31 = 1
		    bufferLength.m_value = bufferLength
		    local29 += 1
		    bufferLength += 4

		    INSN_1803E2B3C:

		    if (local31 == 0)
                goto INSN_1803E2B8F
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local33 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local33
		    elementPointer.m_value = local33

		    INSN_1803E2B8F:
		    local17 += 1
		    local21 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_68_PylonstationCastleDestroyBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803E2DBC
            endif
		    count -= bufferLength

		    [instruction error - managed method being called is null]
		    System.Int64 local31 = 1
		    bufferLength.m_value = bufferLength
		    local29 += 1
		    bufferLength += 4

		    INSN_1803E2DBC:

		    if (local31 == 0)
                goto INSN_1803E2E0F
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local33 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local33
		    elementPointer.m_value = local33

		    INSN_1803E2E0F:
		    local17 += 1
		    local21 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_69_PylonstationCastleClaimBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803E303C
            endif
		    count -= bufferLength

		    [instruction error - managed method being called is null]
		    System.Int64 local31 = 1
		    bufferLength.m_value = bufferLength
		    local29 += 1
		    bufferLength += 4

		    INSN_1803E303C:

		    if (local31 == 0)
                goto INSN_1803E308F
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local33 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local33
		    elementPointer.m_value = local33

		    INSN_1803E308F:
		    local17 += 1
		    local21 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_73_ProgressionBookTechElement(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803E400C
            endif
		    count -= bufferLength

		    [instruction error - managed method being called is null]
		    System.Int64 local31 = 1
		    bufferLength.m_value = bufferLength
		    local29 += 1
		    bufferLength += 4

		    INSN_1803E400C:

		    if (local31 == 0)
                goto INSN_1803E405F
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local33 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local33
		    elementPointer.m_value = local33

		    INSN_1803E405F:
		    local17 += 1
		    local21 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_74_ProgressionBookShapeshiftElement(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803E428C
            endif
		    count -= bufferLength

		    [instruction error - managed method being called is null]
		    System.Int64 local31 = 1
		    bufferLength.m_value = bufferLength
		    local29 += 1
		    bufferLength += 4

		    INSN_1803E428C:

		    if (local31 == 0)
                goto INSN_1803E42DF
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local33 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local33
		    elementPointer.m_value = local33

		    INSN_1803E42DF:
		    local17 += 1
		    local21 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_75_ProgressionBookRecipeElement(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803E450C
            endif
		    count -= bufferLength

		    [instruction error - managed method being called is null]
		    System.Int64 local31 = 1
		    bufferLength.m_value = bufferLength
		    local29 += 1
		    bufferLength += 4

		    INSN_1803E450C:

		    if (local31 == 0)
                goto INSN_1803E455F
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local33 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local33
		    elementPointer.m_value = local33

		    INSN_1803E455F:
		    local17 += 1
		    local21 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_76_ProgressionBookBlueprintElement(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803E478C
            endif
		    count -= bufferLength

		    [instruction error - managed method being called is null]
		    System.Int64 local31 = 1
		    bufferLength.m_value = bufferLength
		    local29 += 1
		    bufferLength += 4

		    INSN_1803E478C:

		    if (local31 == 0)
                goto INSN_1803E47DF
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local33 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local33
		    elementPointer.m_value = local33

		    INSN_1803E47DF:
		    local17 += 1
		    local21 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_83_PerksBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803E5DBC
            endif
		    count -= bufferLength

		    [instruction error - managed method being called is null]
		    System.Int64 local31 = 1
		    bufferLength.m_value = bufferLength
		    local29 += 1
		    bufferLength += 4

		    INSN_1803E5DBC:

		    if (local31 == 0)
                goto INSN_1803E5E0F
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local33 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local33
		    elementPointer.m_value = local33

		    INSN_1803E5E0F:
		    local17 += 1
		    local21 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_108_InventoryBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local16 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = chunk.GetBufferLength(local16) //(Int32 index)

		    if (local8 != bufferLength)

		        chunk.ResizeUninitialized(local16, local8) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local26 = 0

		    if ( <= local26)
                goto INSN_1803C4141
            endif
		    bufferLength += 12
		    ulong local27 = 0
		    System.Int32 0 = 0
		    local27 += count

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_1803C407C
            endif

		    ProjectM.Network.NetworkId item = .Item

		    INSN_1803C407C:
		      = local8.
		      = local8.
		      = local8.
		    System.Int32 0 = 0
		      = this.

		    System.Boolean boolean2 = .Equals()
		      = this.
		    System.Int64 local32 = 1

		    [instruction error - managed method being called is null]

		    System.Boolean boolean3 = local32.Equals()
		      = this.

		    System.Boolean boolean4 = local32.Equals()
		    System.Int64 local40 = 1
		    local26 += 1
		    this. = constant9
		    this. = local40

		    INSN_1803C4141:

		    if (local40 == 0)
                goto INSN_1803C418A
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = local32.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    System.Int32 currentFrame = this.CurrentFrame
		    //UNKNOWN CLASS OFFSET READ HERE
		    elementPointer.m_value = currentFrame
		      = bufferLength.
		    local26.m_value = currentFrame

		    INSN_1803C418A:
		    local26 += 4
		    local16 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_121_Script_BloodKey_SenseCastle_Entry(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		ulong local4 = 0
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local15 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    [instruction error - managed method being called is null]
		    ulong local20 = 0

		    System.Int32 bufferLength = chunk.GetBufferLength(local15) //(Int32 index)

		    if (chunk != bufferLength)

		        chunk.ResizeUninitialized(local15, local20) //(Int32 index, Int32 length)
		    endif
            
		    ulong local25 = 0

		    [instruction error - managed method being called is null]
		    ulong local26 = 0
		    System.Int32 0 = 0
		    local26 += local26
		      = count.
		      = count.

		    System.Boolean boolean = ProjectM.Network.SyncFloat3.Equals()
		      = bufferLength.
		    System.Int64 local29 = 1

		    System.Boolean boolean2 = local29.Equals(0) //(UInt32 obj)
		    System.Int64 local32 = 1
		    local26 += 1
		    bufferLength.m_value = constant7
		    bufferLength += 16
		    count += 20

		    if (local32 == 0)
                goto INSN_1803C66C8
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = local29.Item
		    ulong local34 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    elementPointer.m_value = local34
		      = local26.
		    elementPointer.m_value = local34

		    INSN_1803C66C8:
		    bufferLength += 4
		    local15 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_125_AbilityChargeCooldowns(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local16 = 0
		System.Int32 m_Length = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local19 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = chunk.GetBufferLength(local16) //(Int32 index)

		    if (local8 != bufferLength)

		        chunk.ResizeUninitialized(local16, local8) //(Int32 index, Int32 length)
		    else
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local26 = 0

		    if ( <= local26)
                goto INSN_1803C71D9
            endif
		    System.Int32 0 = 0
		      = local19.
		    System.Int32 0 = 0
		      = local19.

		    [instruction error - managed method being called is null]
		      = bufferLength.
		    System.Int64 local28 = 1

		    System.Boolean boolean = local28.Equals(m_Length) //(Single obj)
		      = bufferLength.

		    System.Boolean boolean2 = local28.Equals(m_Length) //(Single obj)
		    System.Int64 local34 = 1
		    bufferLength. = local34
		    local26 += 1
		    bufferLength += 12
		    local19 += 20

		    INSN_1803C71D9:

		    if (local34 == 0)
                goto INSN_1803C721D
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = local28.Item
		    ulong local36 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    elementPointer.m_value = local36
		      = local26.
		    local19.m_value = local36

		    INSN_1803C721D:
		    local19 += 4
		    local16 += 1

		    System.Int32 count2 = bufferLength.Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_128_FollowerBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803C797F
            endif
		    ulong local30 = 0
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_1803C7922
            endif

		    ProjectM.Network.NetworkId item = .Item

		    INSN_1803C7922:
		    item += bufferLength

		    System.Boolean boolean2 = .Equals()
		    System.Int64 local35 = 1
		    bufferLength.m_value = item
		    local29 += 1
		    bufferLength += 8

		    INSN_1803C797F:

		    if (local35 == 0)
                goto INSN_1803C79CA
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local37 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local37
		    local21.m_value = local37

		    INSN_1803C79CA:
		    local21 += 4
		    local17 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_165_CastleBuildingAttachToParentsBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803CFD4F
            endif
		    ulong local30 = 0
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_1803CFCF2
            endif

		    ProjectM.Network.NetworkId item = .Item

		    INSN_1803CFCF2:
		    item += bufferLength

		    System.Boolean boolean2 = .Equals()
		    System.Int64 local35 = 1
		    bufferLength.m_value = item
		    local29 += 1
		    bufferLength += 8

		    INSN_1803CFD4F:

		    if (local35 == 0)
                goto INSN_1803CFD9A
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local37 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local37
		    local21.m_value = local37

		    INSN_1803CFD9A:
		    local21 += 4
		    local17 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_166_CastleBuildingAttachedChildrenBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803D005F
            endif
		    ulong local30 = 0
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_1803D0002
            endif

		    ProjectM.Network.NetworkId item = .Item

		    INSN_1803D0002:
		    item += bufferLength

		    System.Boolean boolean2 = .Equals()
		    System.Int64 local35 = 1
		    bufferLength.m_value = item
		    local29 += 1
		    bufferLength += 8

		    INSN_1803D005F:

		    if (local35 == 0)
                goto INSN_1803D00AA
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local37 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local37
		    local21.m_value = local37

		    INSN_1803D00AA:
		    local21 += 4
		    local17 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_172_BloodHuntBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion
		ulong local5 = 0

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local5) //(Int32 index)

		    if (local5 != bufferLength)

		        .ResizeUninitialized(local5, local5) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local24 = 0

		    if ( <= local24)
                goto INSN_1803D15B7
            endif
		    count -= bufferLength
		      = local5.

		    [instruction error - managed method being called is null]
		    System.Int64 local26 = 1

		    [instruction error - managed method being called is null]
		    System.Int64 local28 = 1
		    local5. = bufferLength
		    local24 += 1
		    local5 += 8

		    INSN_1803D15B7:

		    if (local28 == 0)
                goto INSN_1803D160A
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local30 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local30
		    elementPointer.m_value = local30

		    INSN_1803D160A:
		    local5 += 1
		    local5 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_176_AllyPermission(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local16 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local19 = 0

		    [instruction error - managed method being called is null]
		    ulong local21 = 0

		    System.Int32 bufferLength = local21.GetBufferLength(local16) //(Int32 index)

		    if (local8 != bufferLength)

		        local21.ResizeUninitialized(local16, local8) //(Int32 index, Int32 length)
		    else
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local27 = 0

		    if ( <= local27)
                goto INSN_1803D21D4
            endif
		    local27 += count
		      = local19.

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_1803D214D
            endif

		    ProjectM.Network.NetworkId item = .Item

		    INSN_1803D214D:
		    System.Int32 0 = 0

		    [instruction error - managed method being called is null]
		      = this.
		    System.Int64 local32 = 1

		    System.Boolean boolean2 = local32.Equals()
		    System.Int64 local35 = 1
		    this. = local35
		    local27 += 1
		    local19 += 16

		    INSN_1803D21D4:

		    if (local35 == 0)
                goto INSN_1803D2214
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = local32.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    System.Int32 currentFrame = this.CurrentFrame
		    //UNKNOWN CLASS OFFSET READ HERE
		    elementPointer.m_value = currentFrame
		      = local27.
		    local19.m_value = currentFrame

		    INSN_1803D2214:
		    local19 += 4
		    local16 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_179_ActiveServantMission(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		ulong local4 = 0
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local16 = 0
		System.Int32 m_Length = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = chunk.GetBufferLength(local16) //(Int32 index)

		    if (local8 != bufferLength)

		        chunk.ResizeUninitialized(local16, local8) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local27 = 0

		    if ( <= local27)
                goto INSN_1803D2D6A
            endif
		    bufferLength += 8
		    local27 += count
		      = this.
		      = this.
		      = this.
		    ulong local29 = 0
		      = this.

		    System.Boolean boolean = local8.HasComponent(local16) //(Entity entity)

		    if (boolean == False)
                goto INSN_1803D2BE4
            endif
		      = this.

		    ProjectM.Network.NetworkId item = local8.Item

		    INSN_1803D2BE4:

		    System.Boolean boolean2 = local8.HasComponent()

		    if (boolean2 == False)
                goto INSN_1803D2C18
            endif

		    ProjectM.Network.NetworkId item2 = local8.Item

		    INSN_1803D2C18:

		    System.Boolean boolean3 = local8.HasComponent()

		    if (boolean3 == False)
                goto INSN_1803D2C4C
            endif

		    ProjectM.Network.NetworkId item3 = local8.Item

		    INSN_1803D2C4C:
		    System.Int32 0 = 0
		     += bufferLength
		      = local27.

		    [instruction error - managed method being called is null]
		      = local27.

		    System.Boolean boolean4 = .Equals(m_Length) //(Single obj)

		    System.Boolean boolean5 = .Equals(m_Length) //(Double obj)
		      = local27.
		    System.Int64 local49 = 1

		    [instruction error - managed method being called is null]
		      = local27.

		    System.Boolean boolean6 = .Equals()
		      = local27.

		    System.Boolean boolean7 = .Equals()
		      = local27.
		    System.Int64 local57 = 1

		    System.Boolean boolean8 = .Equals()
		    local27. = bufferLength
		    System.Boolean local60 = boolean8 == False
		    System.Boolean local61 = local57 != 0
		    local27 += 1
		    local27. = bufferLength
		    local27. = bufferLength
		    local27 += 48

		    INSN_1803D2D6A:

		    if (local60 == False)
                goto INSN_1803D2DAF
            endif

		    Unity.Entities.DynamicBuffer`1<T> item4 = local60.Item
		    ulong local63 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    //UNKNOWN CLASS OFFSET READ HERE
		    elementPointer.m_value = local63
		      = local27.
		    local27.m_value = local63

		    INSN_1803D2DAF:
		    local27 += 4
		    local16 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_180_ActionBarSlotElement(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803D325C
            endif
		    count -= bufferLength

		    [instruction error - managed method being called is null]
		    System.Int64 local31 = 1
		    bufferLength.m_value = bufferLength
		    local29 += 1
		    bufferLength += 4

		    INSN_1803D325C:

		    if (local31 == 0)
                goto INSN_1803D32AF
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local33 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local33
		    elementPointer.m_value = local33

		    INSN_1803D32AF:
		    local17 += 1
		    local21 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_182_AchievementInProgressElement(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion
		ulong local5 = 0

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local5) //(Int32 index)

		    if (local5 != bufferLength)

		        .ResizeUninitialized(local5, local5) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local24 = 0

		    if ( <= local24)
                goto INSN_1803D37C5
            endif
		    count -= bufferLength
		      = local5.

		    [instruction error - managed method being called is null]
		    System.Int64 local26 = 1

		    [instruction error - managed method being called is null]
		    System.Int64 local28 = 1
		    local5. = bufferLength
		    local24 += 1
		    local5 += 8

		    INSN_1803D37C5:

		    if (local28 == 0)
                goto INSN_1803D3818
            endif

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    ulong local30 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local30
		    elementPointer.m_value = local30

		    INSN_1803D3818:
		    local5 += 1
		    local5 += 4

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_185_AbilityStateBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.Int32 m_Length = untypedBufferAccessor.m_Length
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local17 = 0
		System.Int32 m_Length2 = untypedBufferAccessor2.m_Length

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = .GetBufferLength(local17) //(Int32 index)

		    if (local7 != bufferLength)

		        .ResizeUninitialized(local17, local7) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local29 = 0

		    if ( <= local29)
                goto INSN_1803D3FFF
            endif
		    ulong local30 = 0
		    System.Int32 0 = 0

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_1803D3FA2
            endif

		    ProjectM.Network.NetworkId item = .Item

		    INSN_1803D3FA2:
		    item += bufferLength

		    System.Boolean boolean2 = .Equals()
		    System.Int64 local35 = 1
		    bufferLength.m_value = item
		    local29 += 1
		    bufferLength += 8

		    INSN_1803D3FFF:

		    if (local35 == 0)
                goto INSN_1803D404A
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local37 = 0

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    elementPointer.m_value = local37
		    local21.m_value = local37

		    INSN_1803D404A:
		    local21 += 4
		    local17 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Write_189_AbilityGroupSlotBuffer(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ChunkAccessors& chunkAccessors, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)
		System.UInt32 globalSystemVersion = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor = UnsafeChunkUtility.GetUntypedBufferAccessor()
		System.UInt32 globalSystemVersion2 = this.GlobalSystemVersion

		SuperUnsafeUntypedBufferAccessor untypedBufferAccessor2 = UnsafeChunkUtility.GetUntypedBufferAccessor()
		ulong local16 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    [instruction error - managed method being called is null]

		    System.Int32 bufferLength = chunk.GetBufferLength(local16) //(Int32 index)

		    if (local8 != bufferLength)

		        chunk.ResizeUninitialized(local16, local8) //(Int32 index, Int32 length)
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local27 = 0

		    if ( <= local27)
                goto INSN_1803D4C52
            endif
		    System.Int32 0 = 0
		    System.Int32 32 = 32

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_1803D4BCC
            endif
		    System.Int32 32 = 32

		    ProjectM.Network.NetworkId item = .Item

		    INSN_1803D4BCC:
		      = this.
		    System.Int32 0 = 0

		    System.Boolean boolean2 = .Equals()
		      = bufferLength.
		    System.Int64 local33 = 1

		    System.Boolean boolean3 = local33.Equals()
		    bufferLength. = boolean3
		    local27 += 1
		    bufferLength += 12

		    INSN_1803D4C52:

		    if (local33 == 0)
                goto INSN_1803D4C94
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = local33.Item

		    System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()
		    System.Int32 currentFrame = this.CurrentFrame
		    //UNKNOWN CLASS OFFSET READ HERE
		    elementPointer.m_value = currentFrame
		      = local27.
		    elementPointer.m_value = currentFrame

		    INSN_1803D4C94:
		    bufferLength += 4
		    local16 += 1

		    System.Int32 count2 = .Count
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void GetSnapshotArchetypeSize(ProjectM.Network.NetworkSnapshotType networkArchetype, System.Int32& snapshotSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void GetFrameChangedArchetypeSize(ProjectM.Network.NetworkSnapshotType networkArchetype, System.Int32& frameChangedSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void WriteComponent(System.Int32 networkedComponentIndex, Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob/ComponentInput& input)

		Unity.Entities.BufferAccessor`1<ProjectM.Network.SnapshotFrameChangedBuffer> bufferAccessor = .GetBufferAccessor<ProjectM.Network.SnapshotFrameChangedBuffer>()

		Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> nativeArray = .GetNativeArray<ProjectM.Network.FrameChanged>()
		System.Int32 local9 = networkedComponentIndex - 1

		if (local9 <= 196)
		     += constant10

		    this.Write_1_Translation()

		    this.Write_2_Rotation()

		    this.Write_3_YieldResourcesOnSalvage()

		    this.Write_4_Vision()

		    this.Write_5_Velocity()

		    this.Write_6_VBloodConsumeSource()

		    this.Write_7_VBloodBoundMapIcon()

		    this.Write_8_VBloodAbilityReplaceBuff()

		    this.Write_9_WaypointMapIcon()

		    this.Write_10_Wallpaper_TwoSplits()

		    this.Write_11_Wallpaper_NotSplit()

		    this.Write_12_Wallpaper_FourSplits()

		    this.Write_13_UserTeam()

		    this.Write_14_UserOwner()

		    this.Write_15_UserMapZoneElement()

		    this.Write_16_UserHealth()

		    this.Write_17_UnlockedVBlood()

		    this.Write_18_UnlockedWaypointElement()

		    this.Write_19_UnitStats()

		    this.Write_20_UnitSpawnHandler()

		    this.Write_21_UnitSpawnerstation()

		    this.Write_22_UnitLevel()

		    this.Write_23_TravelToTargetRadius()

		    this.Write_24_TravelToTarget()

		    this.Write_25_TravelBuff()

		    this.Write_26_Torture()

		    this.Write_27_TimeScale()

		    this.Write_28_TileModel()

		    this.Write_29_TeleportBuff()

		    this.Write_30_TeamAllies()

		    this.Write_31_Team()

		    this.Write_32_TargetDirection()

		    this.Write_33_TargetAoE()

		    this.Write_34_TakeDamageInSun()

		    this.Write_35_SyncedServerDebugSettings()

		    this.Write_36_StoredBlood()

		    this.Write_37_Stealthable()

		    this.Write_38_StationServants()

		    this.Write_39_StaticTransformCompatible()

		    this.Write_40_StartGraveyardMapIcon()

		    this.Write_41_SpellTarget()

		    this.Write_42_SpellMovement()

		    this.Write_43_SpawnSleepingBuff()

		    this.Write_44_SpawnedUnitsBuffer()

		    this.Write_45_Durability()

		    this.Write_46_Shapeshift()

		    this.Write_47_ServerTime()

		    this.Write_48_ServerDebugViewData()

		    this.Write_49_ServerDebugLogs()

		    this.Write_50_ServantPower()

		    this.Write_51_ServantEquipment()

		    this.Write_52_ServantConnectedCoffin()

		    this.Write_53_ServantCoffinstation()

		    this.Write_54_SpawnSequenceForEntity()

		    this.Write_55_ScrollingCombatTextMessage()

		    this.Write_56_Script_BloodAltar_TrackVBloodUnit_Shared()

		    this.Write_57_Salvagestation()

		    this.Write_58_Restricted_InventoryBuffer()

		    this.Write_59_RespawnPointOwnerBuffer()

		    this.Write_60_RespawnPointOwner()

		    this.Write_61_RespawnPoint()

		    this.Write_62_RespawnCharacter()

		    this.Write_63_ResearchBuffer()

		    this.Write_64_RefinementstationRecipesBuffer()

		    this.Write_65_Refinementstation()

		    this.Write_66_QueuedWorkstationCraftAction()

		    this.Write_67_PylonstationUpgradesBuffer()

		    this.Write_68_PylonstationCastleDestroyBuffer()

		    this.Write_69_PylonstationCastleClaimBuffer()

		    this.Write_70_Pylonstation()

		    this.Write_71_ProjectileDestroyData()

		    this.Write_72_ProgressionMapper()

		    this.Write_73_ProgressionBookTechElement()

		    this.Write_74_ProgressionBookShapeshiftElement()

		    this.Write_75_ProgressionBookRecipeElement()

		    this.Write_76_ProgressionBookBlueprintElement()

		    this.Write_77_Prisonstation()

		    this.Write_78_PrisonCell()

		    this.Write_79_PlayerMapIcon()

		    this.Write_80_PlayerCharacter()

		    this.Write_81_PlaceTilemodelAbility()

		    this.Write_82_PlacementDestroyData()

		    this.Write_83_PerksBuffer()

		    this.Write_84_PavementBonusSource()

		    this.Write_85_PavementBonus()

		    this.Write_86_NPCServantColorIndex()

		    this.Write_87_NetworkedSpawnChainChild()

		    this.Write_88_UserHeartCount()

		    this.Write_89_User()

		    this.Write_90_NetworkInterpolated_Shared()

		    this.Write_91_InputCommandState()

		    this.Write_92_InputCommandDataProxy()

		    this.Write_93_InputCommandData()

		    this.Write_94_NameableInteractable()

		    this.Write_95_Movement()

		    this.Write_96_Mounter()

		    this.Write_97_MountBuff()

		    this.Write_98_Mountable()

		    this.Write_99_MapIconTargetEntity()

		    this.Write_100_MapIconPosition()

		    this.Write_101_MapCollision()

		    this.Write_102_LifeTime()

		    this.Write_103_LifeLeech()

		    this.Write_104_LastTranslation()

		    this.Write_105_JumpFromCliffsTravelBuff()

		    this.Write_106_IsSpellControlled()

		    this.Write_107_InventoryOwner()

		    this.Write_108_InventoryBuffer()

		    this.Write_109_InteractedUpon()

		    this.Write_110_HybridModelSeed()

		    this.Write_111_DeathRagdollForce()

		    this.Write_112_Height()

		    this.Write_113_Health()

		    this.Write_114_SpiderCocoon_DataShared()

		    this.Write_115_Script_Wounded_DataShared()

		    this.Write_116_Script_Summon_Castle_DataShared()

		    this.Write_117_Script_Siphon_Blood_Buff_DataShared()

		    this.Write_118_Script_SetFlyingHeightVision_Buff_DataShared()

		    this.Write_119_Script_GarlicAreaDebuff_DataShared()

		    this.Write_120_Script_DamageZone_SingleTarget_Shared()

		    this.Write_121_Script_BloodKey_SenseCastle_Entry()

		    this.Write_122_Script_Blood_CrimsonBeam_DataShared()

		    this.Write_123_RotateOverTimeData()

		    this.Write_124_Example_ExplosiveBarrel_DataShared()

		    this.Write_125_AbilityChargeCooldowns()

		    this.Write_126_AbilityChargeBuff_DataShared()

		    this.Write_127_Script_InspectTarget_Data()

		    this.Write_128_FollowerBuffer()

		    this.Write_129_FeedableInventory()

		    this.Write_130_FadeToBlack_Manual()

		    this.Write_131_FactionReference()

		    this.Write_132_Experience()

		    this.Write_133_Equippable()

		    this.Write_134_Equipment()

		    this.Write_135_EntityOwner()

		    this.Write_136_EntityCreator()

		    this.Write_137_Energy()

		    this.Write_138_Emoter()

		    this.Write_139_EditableTileModel()

		    this.Write_140_DynamicCollision()

		    this.Write_141_Door()

		    this.Write_142_DismantleDestroyData()

		    this.Write_143_DestroyAfterDuration()

		    this.Write_144_DeathPvPTimer()

		    this.Write_145_DayNightCycle()

		    this.Write_146_Dash()

		    this.Write_147_CustomizationFeatures()

		    this.Write_148_CryptSelection()

		    this.Write_149_CreatedTime()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	System.Void Execute(System.Int32 jobIndex)
		ulong local2 = 0
		ulong local3 = 0

		System.Int32 length = this.Length
		System.Int32 8 = 8

		ProjectM.Network.ScheduleUtility.CalculateStartIndexAndCount()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		Unity.Collections.NativeArray`1<T> nativeArray2 = .AsArray()
		 += 

		if ( < constant16)
		      = jobIndex.
		      = jobIndex.
		      = jobIndex.

		    this.GetFrameChangedArchetypeSize()
		      = jobIndex.

		    this.GetFrameChangedArchetypeSize()
		      = jobIndex.
		      = jobIndex.

		    if (nativeArray2 > 0)
		        nativeArray2 += local3
		        System.Int64 local12 = nativeArray2 * 28

		        this.WriteComponent()
		        local3 += 1
		    endif
            
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.UpToDateUserBitMask> upToDateUserBitMaskType = this.UpToDateUserBitMaskType

		    System.Boolean boolean = this.Has<ProjectM.Network.UpToDateUserBitMask>(upToDateUserBitMaskType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		    if (boolean == False)
                goto INSN_1803C0BCB
            endif
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.FrameChanged> lastFrameChangedType = this.LastFrameChangedType

		    Unity.Collections.NativeArray`1<ProjectM.Network.FrameChanged> nativeArray3 = this.GetNativeArray<ProjectM.Network.FrameChanged>(lastFrameChangedType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Network.UpToDateUserBitMask> upToDateUserBitMaskType2 = this.UpToDateUserBitMaskType

		    Unity.Collections.NativeArray`1<ProjectM.Network.UpToDateUserBitMask> nativeArray4 = this.GetNativeArray<ProjectM.Network.UpToDateUserBitMask>(upToDateUserBitMaskType2) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		    if (constant28 <= 0)
                goto INSN_1803C0BCB
            endif
		    System.Int32 currentFrame = this.CurrentFrame

		    while (constant37 == currentFrame)
		        ulong local22 = 0
		        local20. = local22

		        while (constant37 == currentFrame)
		        endwhile
                
		        goto INSN_1803C0BBD
                
		         += 1
		        jobIndex += 48
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	static T* GetSnapshotPointer(System.Byte* snapshotArray, System.Int32 entityIndex, System.Int32 componentOffset, System.Int32 archetypeSize)
		System.Int32 local4 = entityIndex * archetypeSize
		 += snapshotArray
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UpdateSnapshotsSystem/UpdateSnapshotJob
	static T* GetFrameChangedPointer(System.Byte* frameChangedArray, System.Int32 entityIndex, System.Int32 frameChangedIndexOffset, System.Int32 archetypeSize)

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<System.Int32>()
		System.Int32 local5 = int32 * frameChangedIndexOffset
		System.Int32 local6 = entityIndex * archetypeSize
		local5 += local6
		local5 += frameChangedArray
		return local5


