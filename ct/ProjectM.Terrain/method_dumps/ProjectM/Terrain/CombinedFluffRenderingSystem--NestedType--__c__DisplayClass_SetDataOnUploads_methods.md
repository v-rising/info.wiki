Type: <>c__DisplayClass_SetDataOnUploads


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads
	System.Void OriginalLambdaBody()
		ulong local1 = 0
		ulong local2 = 0

		System.Int32 local3 = this.Length

		if (local3 > 0)
		    ulong local4 = 0

		    T local5 = this.Item
		      = .
		    Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffTransform> local7 = this.batchedTransformsType

		    Unity.Entities.BufferAccessor`1<ProjectM.Terrain.BatchedFluffTransform> local8 = this.GetBufferAccessor<ProjectM.Terrain.BatchedFluffTransform>()
		    Unity.Entities.ComponentTypeHandle`1<Unity.Rendering.RenderBounds> local9 = this.renderBoundsType

		    Unity.Collections.NativeArray`1<Unity.Rendering.RenderBounds> local10 = this.GetNativeArray<Unity.Rendering.RenderBounds>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedRenderingData> local11 = this.batchedRenderingDataType

		    Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedRenderingData> local12 = this.GetNativeArray<ProjectM.Terrain.BatchedRenderingData>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffBatchData> local13 = this.batchedRenderBoundsType

		    Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedFluffBatchData> local14 = this.GetNativeArray<ProjectM.Terrain.BatchedFluffBatchData>()
		    ulong local15 = 0
		    ulong local16 = 0

		    System.Int32 local17 = .Count

		    if (local17 > 0)
		        local4 += 1

		        Unity.Entities.DynamicBuffer`1<T> local18 = .Item

		        Unity.Rendering.RenderBounds local21 = SLSNativeArrayExtensions.GetElementAsRef<Unity.Rendering.RenderBounds>()

		        ProjectM.Terrain.BatchedRenderingData local23 = SLSNativeArrayExtensions.GetElementAsRef<ProjectM.Terrain.BatchedRenderingData>()

		        ProjectM.Terrain.BatchedFluffBatchData local25 = SLSNativeArrayExtensions.GetElementAsRef<ProjectM.Terrain.BatchedFluffBatchData>()
		        local25.VisibilityDirtied = True
		        local21.Value = constant51

		        System.Int32 local26 = .Count

		        if (local26 > 0)

		            System.Int32 local27 = .Dequeue()
		        else
		            System.Int32 local28 = this.lastAllocatedIndex
		            System.Int32 local29 = local28 + 1
		            this.lastAllocatedIndex = local29
		        endif
                
		        Unity.Collections.NativeArray`1<System.Int32> local30 = this.allocatedIndexes
		        local30.m_Buffer = local28
		        local23.AllocationStart = constant46

		        System.Int32 local31 = .Length
		        ulong local32 = 0
		        local23.InstanceVertexCount = 0
		        local23.AllocationCount = constant46
		        ulong local33 = 0

		        System.Single local34 = UnityEngine.Random.Range(local33, 2564) //(Single minInclusive, Single maxInclusive)
		        local23.DummyPadding = local34
		        ulong local35 = 0

		        System.Int32 local36 = .Length

		        if (local36 <= 0)
                    goto INSN_182B2178E
                endif
		        System.Int32 0 = 0

		        while (local35 < 64)

		            T local37 = .Item
		            ulong local38 = 0
		              = .
		              = .

		            ProjectM.Terrain.BatchedFluffTransform local43 = .get_Item()
		            ulong local45 = 0
		              = local43.
		              = local43.
		              = local43.

		            Unity.Mathematics.float4 local46 = Unity.Mathematics.math.mul()
		            ulong local47 = 0
		              = local43.
		              = local43.
		              = local43.

		            Unity.Mathematics.float4 local49 = Unity.Mathematics.math.mul()
		            ulong local50 = 0
		              = local43.
		              = local43.
		              = local43.

		            Unity.Mathematics.float4 local52 = Unity.Mathematics.math.mul()
		            local35 += 1
		            Unity.Collections.NativeArray`1<ProjectM.Terrain.FluffInstanceData> local53 = this.payloadNativeArray
		            local53.m_Buffer = constant82



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads
	System.Void ReadFromDisplayClass(ProjectM.Terrain.CombinedFluffRenderingSystem/<>c__DisplayClass34_1& displayClass)
		System.Int32 lastAllocatedIndex = displayClass.lastAllocatedIndex
		this.chunksToUpload = constant1
		this.lastAllocatedIndex = lastAllocatedIndex
		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffTransform> batchedTransformsType = displayClass.batchedTransformsType
		this.batchedTransformsType = batchedTransformsType
		Unity.Entities.ComponentTypeHandle`1<Unity.Rendering.RenderBounds> renderBoundsType = displayClass.renderBoundsType
		this.renderBoundsType = renderBoundsType
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedRenderingData> batchedRenderingDataType = displayClass.batchedRenderingDataType
		this.batchedRenderingDataType = batchedRenderingDataType
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffBatchData> batchedRenderBoundsType = displayClass.batchedRenderBoundsType
		this.batchedRenderBoundsType = batchedRenderBoundsType
		Unity.Collections.NativeQueue`1<System.Int32> freeIndexQueue = displayClass.freeIndexQueue
		this.freeIndexQueue = freeIndexQueue
		Unity.Collections.NativeArray`1<System.Int32> allocatedIndexes = displayClass.allocatedIndexes
		this.allocatedIndexes = allocatedIndexes
		Unity.Collections.NativeArray`1<ProjectM.Terrain.FluffInstanceData> payloadNativeArray = displayClass.payloadNativeArray
		this.payloadNativeArray = payloadNativeArray
		Unity.Collections.NativeArray`1<ProjectM.Terrain.FluffUploadData> payloadAllocationNativeArray = displayClass.payloadAllocationNativeArray
		this.payloadAllocationNativeArray = payloadAllocationNativeArray
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads
	System.Void WriteToDisplayClass(ProjectM.Terrain.CombinedFluffRenderingSystem/<>c__DisplayClass34_1& displayClass)
		System.Int32 lastAllocatedIndex = this.lastAllocatedIndex
		displayClass.chunksToUpload = constant1
		displayClass.lastAllocatedIndex = lastAllocatedIndex
		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffTransform> batchedTransformsType = this.batchedTransformsType
		displayClass.batchedTransformsType = batchedTransformsType
		Unity.Entities.ComponentTypeHandle`1<Unity.Rendering.RenderBounds> renderBoundsType = this.renderBoundsType
		displayClass.renderBoundsType = renderBoundsType
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedRenderingData> batchedRenderingDataType = this.batchedRenderingDataType
		displayClass.batchedRenderingDataType = batchedRenderingDataType
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffBatchData> batchedRenderBoundsType = this.batchedRenderBoundsType
		displayClass.batchedRenderBoundsType = batchedRenderBoundsType
		Unity.Collections.NativeQueue`1<System.Int32> freeIndexQueue = this.freeIndexQueue
		displayClass.freeIndexQueue = freeIndexQueue
		Unity.Collections.NativeArray`1<System.Int32> allocatedIndexes = this.allocatedIndexes
		displayClass.allocatedIndexes = allocatedIndexes
		Unity.Collections.NativeArray`1<ProjectM.Terrain.FluffInstanceData> payloadNativeArray = this.payloadNativeArray
		displayClass.payloadNativeArray = payloadNativeArray
		Unity.Collections.NativeArray`1<ProjectM.Terrain.FluffUploadData> payloadAllocationNativeArray = this.payloadAllocationNativeArray
		displayClass.payloadAllocationNativeArray = payloadAllocationNativeArray
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.CombinedFluffRenderingSystem componentSystem, ProjectM.Terrain.CombinedFluffRenderingSystem/<>c__DisplayClass34_1& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass34_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads/ProjectM.Terrain.RunWithoutJobSystem_0000033F$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_SetDataOnUploads
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


