Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.MountInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.MountInitBuff& mount, ProjectM.SpellTarget& spellTarget)
		System.Int32 108 = 108
		ulong local6 = 0
		ulong local7 = 0

		ProjectM.Shared.DestroyUtility.Destroy()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.Mountable item = .Item

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        T item2 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        .Set()

		        Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		        .Set()

		        Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		        .Set()

		        .set_Item()
		    endif
            
		    ProjectM.MountInitSystem_Server <>4__this = this.<>4__this
		    ulong local28 = 0

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		    ulong local30 = 0

		    System.Boolean boolean3 = <>4__this.Exists(local28) //(Entity entity)

		    if (boolean3 != False)
                goto INSN_18065D750
            endif

		    .set_Item(local28, local30) //(Entity entity, T value)

		    System.Boolean boolean4 = .TryGetValue(local28, local30) //(TKey key, TValue& item)

		    if (boolean4 == False)
                goto INSN_18065D750
            endif
		    EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		    ulong local34 = 0
		    System.Int32 2 = 2

		    System.Boolean boolean5 = ProjectM.BuffUtility.TrySpawnBuff()

		    if (boolean5 == False)
                goto INSN_18065D750
            endif

		    .SetComponent<ProjectM.SpellTarget>()

		    INSN_18065D750:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.MountInitSystem_Server/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.destroyCommandBuffer = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = displayClass.getFloatModifications
		this.getFloatModifications = getFloatModifications
		ProjectM.MountInitSystem_Server <>4__this = displayClass.<>4__this
		this. = 
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = displayClass.prefabLookup
		System.Int64 local5 = 2
		this.prefabLookup = prefabLookup
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = spawnCommandBuffer
		this.getBuffComponentFuncs = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.MountInitSystem_Server/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.destroyCommandBuffer = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getFloatModifications = this.getFloatModifications
		displayClass.getFloatModifications = getFloatModifications
		displayClass. = 
		ProjectM.MountInitSystem_Server <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = this.prefabLookup
		System.Int64 local5 = 2
		displayClass.prefabLookup = prefabLookup
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = spawnCommandBuffer
		displayClass.getBuffComponentFuncs = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MountInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData_Tag`1/Runtime<ProjectM.MountInitBuff> runtime_mount = runtimes.runtime_mount
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MountInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.MountInitBuff mountInitBuff = .For(local5) //(Int32 i)

		    ProjectM.SpellTarget spellTarget = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.MountInitSystem_Server componentSystem, ProjectM.MountInitSystem_Server/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MountInitSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mountable> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Mountable>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Mountable_0 = constant11
		this._ComponentDataFromEntity_Mountable_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mounter> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Mounter>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Mounter_1 = constant13
		this._ComponentDataFromEntity_Mounter_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MountInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MountInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MountInitSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


