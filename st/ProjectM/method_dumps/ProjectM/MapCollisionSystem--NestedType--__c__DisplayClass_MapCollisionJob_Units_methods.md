Type: <>c__DisplayClass_MapCollisionJob_Units


	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.LastTranslation& lastPosition, Unity.Transforms.Translation& position, ProjectM.MapCollision& mapCollision)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkInterpolated_Client> getNetworkInterpolated_Client = this.getNetworkInterpolated_Client
		Unity.Entities.LookupCache m_Cache = this.getNetworkInterpolated_Client.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled> getIsSpellControlled = this.getIsSpellControlled
		Unity.Entities.LookupCache m_Cache2 = this.getIsSpellControlled.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGUID = this.getPrefabGUID
		Unity.Entities.LookupCache m_Cache3 = this.getPrefabGUID.m_Cache
		System.Boolean isClient = this.isClient

		ProjectM.MapCollisionSystem.ExecuteJob()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units
	System.Void ReadFromDisplayClass(ProjectM.MapCollisionSystem/<>c__DisplayClass5_0& displayClass)
		System.Boolean isClient = displayClass.isClient
		  = displayClass.
		this.isClient = isClient
		this.mapData = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGUID = displayClass.getPrefabGUID
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getPrefabGUID.m_Cache
		this.getPrefabGUID = getPrefabGUID
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled> getIsSpellControlled = displayClass.getIsSpellControlled
		this.getPrefabGUID.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getIsSpellControlled.m_Cache
		this.getIsSpellControlled = getIsSpellControlled
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkInterpolated_Client> getNetworkInterpolated_Client = displayClass.getNetworkInterpolated_Client
		this.getIsSpellControlled.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = displayClass.getNetworkInterpolated_Client.m_Cache
		this.getNetworkInterpolated_Client = getNetworkInterpolated_Client
		this.getNetworkInterpolated_Client.m_Cache = m_Cache3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units
	System.Void WriteToDisplayClass(ProjectM.MapCollisionSystem/<>c__DisplayClass5_0& displayClass)
		System.Boolean isClient = this.isClient
		  = this.
		displayClass.isClient = isClient
		displayClass.mapData = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGUID = this.getPrefabGUID
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getPrefabGUID.m_Cache
		displayClass.getPrefabGUID = getPrefabGUID
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled> getIsSpellControlled = this.getIsSpellControlled
		displayClass.getPrefabGUID.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getIsSpellControlled.m_Cache
		displayClass.getIsSpellControlled = getIsSpellControlled
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkInterpolated_Client> getNetworkInterpolated_Client = this.getNetworkInterpolated_Client
		displayClass.getIsSpellControlled.m_Cache = m_Cache2
		Unity.Entities.LookupCache m_Cache3 = this.getNetworkInterpolated_Client.m_Cache
		displayClass.getNetworkInterpolated_Client = getNetworkInterpolated_Client
		displayClass.getNetworkInterpolated_Client.m_Cache = m_Cache3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_position = runtimes.runtime_position
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_18467DCDD
        endif

		Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		ProjectM.LastTranslation lastTranslation = .For(local5) //(Int32 i)

		Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		ProjectM.MapCollision mapCollision = .For(local5) //(Int32 i)

		.OriginalLambdaBody()
		local5 += 1

		INSN_18467DCDD:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units
	System.Void ScheduleTimeInitialize(ProjectM.MapCollisionSystem componentSystem, ProjectM.MapCollisionSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MapCollisionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units/ProjectM.RunWithoutJobSystem_00000E91$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units <>c__DisplayClass_MapCollisionJob_Units = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MapCollisionSystem/ProjectM.<>c__DisplayClass_MapCollisionJob_Units>()
		return


