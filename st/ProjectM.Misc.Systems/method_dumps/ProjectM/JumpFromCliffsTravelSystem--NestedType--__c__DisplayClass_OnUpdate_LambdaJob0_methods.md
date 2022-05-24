Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.JumpFromCliffsTravelBuff& jumpFromCliffsTravelBuff, ProjectM.Buff& buff, ProjectM.Age& age, ProjectM.LifeTime& lifeTime)

		T item = .Item

		T item2 = .Item

		T item3 = .Item

		[instruction error - managed method being called is null]

		if (item3 == 0)

		    if ( > constant20)
		    endif
            
		endif
        

		if ( == constant20)
            goto INSN_180AB2EDC
        endif

		INSN_180AB2EDC:

		if (constant23 != 0)
            goto INSN_180AB2EFB
        endif

		INSN_180AB2EFB:
		  = jumpFromCliffsTravelBuff.

		Unity.Mathematics.float3 float3 = ProjectM.JumpFromCliffsTravelSystem.Throw()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_180AB2FA9
        endif

		ProjectM.PrefabGUID item4 = .Item
		System.Int32 local21 = item4.GuidHash

		INSN_180AB2FA9:

		ProjectM.DebugHelper.LogIfNaN()

		if (boolean != False)
            goto INSN_180AB3017
        endif

		if (boolean != False)
            goto INSN_180AB300D
        endif

		INSN_180AB300D:

		if (1 == 0)
            goto INSN_180AB30AD
        endif

		INSN_180AB3017:

		Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz()

		Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalize()

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		INSN_180AB30AD:

		.set_Item()

		.set_Item()

		.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.JumpFromCliffsTravelSystem/<>c__DisplayClass0_0& displayClass)
		System.Boolean isServer = displayClass.isServer
		this.isServer = isServer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.JumpFromCliffsTravelSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.isServer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Buff> runtime_buff = runtimes.runtime_buff
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.JumpFromCliffsTravelBuff jumpFromCliffsTravelBuff = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)

		    ProjectM.LifeTime lifeTime = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.JumpFromCliffsTravelSystem componentSystem, ProjectM.JumpFromCliffsTravelSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(JumpFromCliffsTravelSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant13
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_LastTranslation_1 = constant16
		this._ComponentDataFromEntity_LastTranslation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Rotation_2 = constant20
		this._ComponentDataFromEntity_Rotation_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_3 = constant22
		this._ComponentDataFromEntity_PrefabGUID_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000007E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.JumpFromCliffsTravelSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


