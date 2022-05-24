Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.InsideInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.InsideInitBuff& mount, ProjectM.SpellTarget& spellTarget)
		ulong local6 = 0

		ProjectM.Shared.DestroyUtility.Destroy()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.Residency item = .Item
		    ProjectM.InsideInitSystem_Server <>4__this = this.<>4__this
		    ulong local13 = 0

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		    ulong local15 = 0

		    System.Boolean boolean2 = <>4__this.Exists(local13) //(Entity entity)

		    if (boolean2 == False)

		        .set_Item(local13, local15) //(Entity entity, T value)

		        System.Boolean boolean3 = .TryGetValue(local13, local15) //(TKey key, TValue& item)

		        if (boolean3 != False)
		            System.Int32 2 = 2
		            ulong local18 = 0

		            System.Boolean boolean4 = ProjectM.BuffUtility.TrySpawnBuff()

		            if (boolean4 != False)

		                this.SetComponent<ProjectM.SpellTarget>()
		            endif
                    
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.InsideInitSystem_Server/<>c__DisplayClass2_0& displayClass)
		ProjectM.InsideInitSystem_Server <>4__this = displayClass.<>4__this
		this.commandBuffer = constant1
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = displayClass.prefabLookup
		System.Int64 local4 = 2
		this.prefabLookup = prefabLookup
		this.getBuffComponentFuncs = prefabLookup
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookup
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookup
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookup
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookup
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookup
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookup
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = prefabLookup
		this.getBuffComponentFuncs = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.InsideInitSystem_Server/<>c__DisplayClass2_0& displayClass)
		displayClass.commandBuffer = constant1
		ProjectM.InsideInitSystem_Server <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = this.prefabLookup
		System.Int64 local4 = 2
		displayClass.prefabLookup = prefabLookup
		displayClass.getBuffComponentFuncs = prefabLookup
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookup
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookup
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookup
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookup
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookup
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookup
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = prefabLookup
		displayClass.getBuffComponentFuncs = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.InsideInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData_Tag`1/Runtime<ProjectM.InsideInitBuff> runtime_mount = runtimes.runtime_mount
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.InsideInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.InsideInitBuff insideInitBuff = .For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.InsideInitSystem_Server componentSystem, ProjectM.InsideInitSystem_Server/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InsideInitSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Residency> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Residency>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Residency_0 = constant9
		this._ComponentDataFromEntity_Residency_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InsideInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.InsideInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.InsideInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.InsideInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


