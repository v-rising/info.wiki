Type: CalculateDirtyFluffChunksJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CalculateDirtyFluffChunksSystem/CalculateDirtyFluffChunksJob
	System.Void Execute()
		ulong local2 = 0

		.Clear()

		System.Int32 capacity = .Capacity

		System.Int32 length = this.Length

		if (capacity < length)

		    System.Int32 length2 = this.Length

		    .Capacity = length2
		endif
        

		System.Int32 length3 = this.Length

		if (length3 <= 0)
            goto INSN_182B18172
        endif

		T item = this.Item
		Unity.Collections.NativeList`1<ProjectM.BoundsMinMax> local12 = this.DirtyFluffBounds
		local12 += this
		Unity.Collections.NativeList`1<ProjectM.BoundsMinMax> local14 = this.DirtyFluffBounds
		this += 1
		local14 += this
		System.UInt64 local16 = (System.UInt64) this / 320
		local16 += 1
		local16 += local16
		System.UInt64 local17 = (System.UInt64) this / 320
		local17 += local17
		Unity.Collections.LowLevel.Unsafe.UnsafeList* local18 = local12.m_ListData

		[instruction error - managed method being called is null]

		System.Boolean boolean = .TryGetCoreChunk()

		if (boolean == False)
            goto INSN_182B1810B
        endif

		System.Boolean boolean2 = .HasComponent(local2) //(Entity entity)

		if (boolean2 == False)
            goto INSN_182B1810B
        endif

		T item2 = .Item

		[instruction error - managed method being called is null]
		local2 -= item2
		local2 -= item2
		 += item2
		 -= item2
		 -= item2
		 += item2

		ProjectM.BoundsMinMax boundsMinMax = ProjectM.BoundsMinMax.Intersection()
		ulong local33 = 0

		System.Boolean isEmpty = local29.IsEmpty()

		if (isEmpty != False)
            goto INSN_182B1810B
        endif

		.Add(local33, item2) //(TKey key, TValue item)

		INSN_182B1810B:
		local18 += 1

		if (local18 <= local14)
            goto INSN_182B17F70
        endif
		local17 += 1

		if (local17 <= Add)
            goto INSN_182B17F60
        endif
		local2 += 1

		System.Int32 length4 = this.Length

		INSN_182B18172:
		return


