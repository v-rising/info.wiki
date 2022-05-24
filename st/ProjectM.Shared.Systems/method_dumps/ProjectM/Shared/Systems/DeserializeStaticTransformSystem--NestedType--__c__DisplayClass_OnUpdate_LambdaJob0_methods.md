Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.StaticTransformCompatible& staticTransformCompatible)

		if ( != 0)
		      = this.

		    [instruction error - managed method being called is null]

		    if ("StaticTransform Error - Upon load of chunk {0},{1}, Type {2}, expected TransformIndex {3} did not exist! Chunk had {4} static transforms." == 0)

		        System.Int32 length = .Length

		        if ( >= length)
                    goto INSN_180FA4F4F
                endif

		        T item = .Item
		          = .
		          = .
		          = .

		        Unity.Mathematics.float3 position = MathExtensions.GetPosition()
		        System.Single single = position.z
		        translation. = single

		        Unity.Mathematics.quaternion rotation = MathExtensions.GetRotation()
		        rotation.Value = constant30

		        System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		        if (boolean != False)

		            Unity.Mathematics.float3 scale = MathExtensions.GetScale()
		            System.Single single2 = scale.z

		            .set_Item()
		        endif
                

		        .RemoveComponent<ProjectM.DisabledWaitingForTransform>(entity) //(Entity e)

		        System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		        if (boolean2 != False)
                    goto INSN_180FA4F28
                endif

		        .RemoveComponent<Unity.Entities.Disabled>(entity) //(Entity e)

		        INSN_180FA4F28:
		    endif
            
		    return

		    INSN_180FA4F4F:
		    System.Object[] local23 = new System.Object[5]

		    [instruction error - managed method being called is null]

		    if (local25 == 0)
                goto INSN_180FA4FA9
            endif

		    if (local25 == 0)
                goto INSN_180FA5163
            endif

		    INSN_180FA4FA9:
		    local23[0] = local25

		    [instruction error - managed method being called is null]

		    if (local27 == 0)
                goto INSN_180FA5001
            endif

		    if (local27 == 0)
                goto INSN_180FA5183
            endif

		    INSN_180FA5001:
		    local23[1] = local27
		      = this.

		    if (local28 == 0)
                goto INSN_180FA5053
            endif

		    if (local28 == 0)
                goto INSN_180FA51A3
            endif

		    INSN_180FA5053:
		    local23[2] = local28

		    if (local29 == 0)
                goto INSN_180FA50A4
            endif

		    if (local29 == 0)
                goto INSN_180FA51C3
            endif

		    INSN_180FA50A4:
		    local23[3] = local29

		    System.Int32 length2 = .Length

		    if (length2 == 0)
                goto INSN_180FA5102
            endif

		    if (length2 == 0)
                goto INSN_180FA51E3
            endif

		    INSN_180FA5102:
		    local23[4] = length2

		    System.String string = System.String.Format("StaticTransform Error - Upon load of chunk {0},{1}, Type {2}, expected TransformIndex {3} did not exist! Chunk had {4} static transforms.", local23) //(String format, Object[] args)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    throw new System.NullReferenceException()

		    INSN_180FA5163:

		    INSN_180FA5183:

		    INSN_180FA51A3:

		    INSN_180FA51C3:

		    INSN_180FA51E3:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.DeserializeStaticTransformSystem/<>c__DisplayClass6_1& displayClass)
		  = displayClass.
		ProjectM.Shared.Systems.DeserializeStaticTransformSystem/<>c__DisplayClass6_0 cS$<>8__locals1 = displayClass.CS$<>8__locals1
		  = displayClass.
		this.loadedChunk = constant1
		this. = 
		Unity.Entities.DynamicBuffer`1<ProjectM.StaticTransformElement> transformIndexLookup = displayClass.transformIndexLookup
		this.getNonUniformScale = cS$<>8__locals1
		this.transformIndexLookup = transformIndexLookup
		EntityCommandBufferSafe endDeserializeBarrier = displayClass.CS$<>8__locals1.endDeserializeBarrier
		this.getNonUniformScale.m_Cache = 
		this.endDeserializeBarrier = endDeserializeBarrier
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.DeserializeStaticTransformSystem/<>c__DisplayClass6_1& displayClass)
		  = this.
		Unity.Entities.LookupCache m_Cache = this.getNonUniformScale.m_Cache
		displayClass.loadedChunk = constant1
		displayClass. = 
		Unity.Entities.DynamicBuffer`1<ProjectM.StaticTransformElement> transformIndexLookup = this.transformIndexLookup
		displayClass.transformIndexLookup = transformIndexLookup
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.NonUniformScale> getNonUniformScale = this.getNonUniformScale
		displayClass.CS$<>8__locals1 = getNonUniformScale
		EntityCommandBufferSafe endDeserializeBarrier = this.endDeserializeBarrier
		displayClass. = m_Cache
		displayClass.CS$<>8__locals1.endDeserializeBarrier = endDeserializeBarrier
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.StaticTransformCompatible staticTransformCompatible = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.DeserializeStaticTransformSystem componentSystem, ProjectM.Shared.Systems.DeserializeStaticTransformSystem/<>c__DisplayClass6_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DeserializeStaticTransformSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_1& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DisabledDueToNoPlayersInRange> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.DisabledDueToNoPlayersInRange>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_DisabledDueToNoPlayersInRange_0 = constant10
		this._ComponentDataFromEntity_DisabledDueToNoPlayersInRange_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Shared.Systems.RunWithoutJobSystem_000001BF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.DeserializeStaticTransformSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


