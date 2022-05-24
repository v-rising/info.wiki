Type: SetupBatchedFluffInstancesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SpawnFluffEntitiesSystem/SetupBatchedFluffInstancesJob
	System.Void Execute()
		ulong local3 = 0

		System.Int32 length = this.Length

		if (length > 0)

		    T item = this.Item

		    T item2 = this.Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    T item3 = this.Item
		      = .

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)
                goto INSN_18108B5A6
            endif

		    Unity.Transforms.LocalToWorld item4 = .Item
		      = item4.
		      = item4.
		      = item4.

		    Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		    System.Int32 length2 = .Length

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        ..ctor()
		          = this.

		        this.InitializeBuffer<ProjectM.Terrain.BatchedFluffEntityData>()
		    endif
            

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_18108AEC8
            endif

		    ..ctor()
		      = this.

		    this.InitializeBuffer<ProjectM.Terrain.BatchedFluffVisibilities>()

		    INSN_18108AEC8:

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)
                goto INSN_18108AFA0
            endif

		    ProjectM.Terrain.SurfaceBrushIndex value = .Value
		    ulong local22 = 0

		    ..ctor()
		      = this.

		    this.InitializeBuffer<ProjectM.Terrain.BatchedChunkFluffEditorBrushes>()

		    INSN_18108AFA0:

		    Unity.Entities.DynamicBuffer`1<T> item6 = this.Item

		    this.ResizeUninitialized(length2) //(Int32 length)

		    Unity.Entities.DynamicBuffer`1<T> item7 = this.Item

		    this.ResizeUninitialized(length2) //(Int32 length)
		    ulong local28 = 0

		    if (length2 <= 0)
                goto INSN_18108B500
            endif

		    T item8 = this.Item
		      = .

		    Unity.Mathematics.float3 position = MathExtensions.GetPosition()

		    Unity.Mathematics.float3 scale = MathExtensions.GetScale()
		    ulong local37 = 0
		    System.Single local39 =  / 3

		    Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.LocalToTile()

		    if (int2 >= 320)
                goto INSN_18108B2C9
            endif

		    if (int2 >= 320)
                goto INSN_18108B2C9
            endif
		    ulong local43 = 0

		    System.Single single = Unity.Mathematics.math.clamp()

		    System.Single single2 = Unity.Mathematics.math.clamp(single, local43, local43) //(Single x, Single a, Single b)
		    ulong local48 = 0

		    [instruction error - managed method being called is null]

		    .set_Item(local28, local48) //(Int32 index, T value)
		    single2 = single

		    Unity.Mathematics.int2 int22 = ProjectM.Tiles.SpaceConversion.LocalToTile()

		    .set_Item(local28, int22) //(Int32 index, T value)

		    INSN_18108B2C9:
		    System.Object[] local51 = new System.Object[7]
		    local51[0] = local51
		    local51[1] = local51
		    local51[2] = local51
		    local51[3] = local51
		    local51[4] = local51
		    local51[5] = local51
		    local51[6] = local51

		    System.String string = System.String.Format("Batched Fluff was outside of target: {0},{1}. Scale {2}, PrefabLocalToWorld: {3},{4}, FluffPos: {5},{6}", local51) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local28 += 1

		    INSN_18108B500:
		    local3 += 1

		    System.Int32 length3 = this.Length
		endif
        
		return

		INSN_18108B5A6:

		System.String string2 = System.String.Format("A fluff prefab is likely deleted. The converted prefab {0}:{1} does not have LocalToWorld.", length, length) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string2) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SpawnFluffEntitiesSystem/SetupBatchedFluffInstancesJob
	System.Void InitializeBuffer(Unity.Entities.Entity targetEntity, System.Int32 elementCount, System.Nullable`1<T> value, Unity.Entities.BufferFromEntity`1<T> getBuffer)
		ulong local5 = 0

		Unity.Entities.DynamicBuffer`1<T> item = .Item
		  = targetEntity.

		.ResizeUninitialized(elementCount) //(Int32 length)
		ulong local8 = 0

		if (elementCount > 0)
		      = item.

		    [instruction error - managed method being called is null]
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]
		    local8 += 1
		endif
        
		return


