Type: <>c__DisplayClass_NonVampires


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, UnityEngine.Transform transform, ProjectM.Hybrid.HybridModel& hybridModel)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Boolean boolean2 = .Exists(local7) //(Entity entity)

		    if (boolean2 != False)

		        .Add(local7) //(T& value)
		        return
		    endif
            

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)

		        T item2 = .Item
		          = .
		          = .
		          = .

		        Unity.Mathematics.float3 position = .Position
		        System.Single single = position.z

		        System.Boolean boolean4 = .HasComponent()

		        if (boolean4 == False)
                    goto INSN_180AC8021
                endif

		        T item3 = .Item
		          = .

		        INSN_180AC8021:

		        [instruction error - managed method being called is null]
		          = .

		        Unity.Mathematics.float3 forward = .Forward
		        System.Single single2 = forward.z

		        [instruction error - managed method being called is null]
		          = single2.

		        Unity.Mathematics.float3 up = .Up
		        System.Single single3 = up.z

		        [instruction error - managed method being called is null]
		          = single3.

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		        transform.SetPositionAndRotation()
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/<>c__DisplayClass6_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> mountedEntities = displayClass.mountedEntities
		this.mountedEntities = mountedEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires
	System.Void WriteToDisplayClass(ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> mountedEntities = this.mountedEntities
		displayClass.mountedEntities = mountedEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    UnityEngine.Transform transform = .For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModel hybridModel = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.GetAndSetHybridModelTransformSystem componentSystem, ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GetAndSetHybridModelTransformSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mounter> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Mounter>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Mounter_0 = constant15
		this._ComponentDataFromEntity_Mounter_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RagdollDriven> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.RagdollDriven>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_RagdollDriven_1 = constant19
		this._ComponentDataFromEntity_RagdollDriven_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_LocalToWorld_2 = constant23
		this._ComponentDataFromEntity_LocalToWorld_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelOffset> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Hybrid.HybridModelOffset>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_HybridModelOffset_3 = constant25
		this._ComponentDataFromEntity_HybridModelOffset_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires <>c__DisplayClass_NonVampires = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires>()
		return


