Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity)

		if (constant13 != 0)

		    System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		    if (boolean == False)
                goto INSN_1827A1A05
            endif
		endif
        

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1827A174F
        endif

		ProjectM.Network.NetworkId item = .Item

		INSN_1827A174F:
		System.Object[] local6 = new System.Object[7]
		ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem <>4__this = this.<>4__this

		Unity.Entities.World world = <>4__this.World
		System.String Name = world.<Name>k__BackingField

		if (Name == 0)
            goto INSN_1827A17AF
        endif

		if (world == 0)
            goto INSN_1827A1A12
        endif

		INSN_1827A17AF:
		local6[0] = Name
		System.Int32 currentFrame = this.currentFrame

		if (currentFrame == 0)
            goto INSN_1827A1800
        endif

		if (currentFrame == 0)
            goto INSN_1827A1A32
        endif

		INSN_1827A1800:
		local6[1] = currentFrame

		if (currentFrame == 0)
            goto INSN_1827A1855
        endif

		if (currentFrame == 0)
            goto INSN_1827A1A52
        endif

		INSN_1827A1855:
		local6[2] = currentFrame
		ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem <>4__this2 = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this2.EntityManager

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, entity) //(EntityManager entityManager, Entity entity)

		if (debugName == 0)
            goto INSN_1827A18B0
        endif

		if (debugName == 0)
            goto INSN_1827A1A72
        endif

		INSN_1827A18B0:
		local6[3] = debugName

		if (debugName == 0)
            goto INSN_1827A18FF
        endif

		if (debugName == 0)
            goto INSN_1827A1A92
        endif

		INSN_1827A18FF:
		local6[4] = debugName

		if (debugName == 0)
            goto INSN_1827A194D
        endif

		if (debugName == 0)
            goto INSN_1827A1AB2
        endif

		INSN_1827A194D:
		local6[5] = debugName

		if (debugName == 0)
            goto INSN_1827A19A0
        endif

		if (debugName == 0)
            goto INSN_1827A1AD2
        endif

		INSN_1827A19A0:
		local6[6] = debugName

		System.String string = System.String.Format("{0} ENTITY_SPAWNED_NET (f: {1}, t: {2}): {3} ({4}) NetworkId: {5}:{6}", local6) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)

		INSN_1827A1A05:
		return
		throw new System.NullReferenceException()

		INSN_1827A1A12:

		INSN_1827A1A32:

		INSN_1827A1A52:

		INSN_1827A1A72:

		INSN_1827A1A92:

		INSN_1827A1AB2:

		INSN_1827A1AD2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/<>c__DisplayClass3_0& displayClass)
		this.onlyNetworked = constant1
		ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Int32 currentFrame = displayClass.currentFrame
		this.currentFrame = currentFrame
		System.Double currentTime = displayClass.currentTime
		this.currentTime = currentTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.onlyNetworked = constant1
		ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		System.Int32 currentFrame = this.currentFrame
		displayClass.currentFrame = currentFrame
		System.Double currentTime = this.currentTime
		displayClass.currentTime = currentTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		this._runtimes = local4

		this.IterateEntities(chunk, local4) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem componentSystem, ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/<>c__DisplayClass3_0& displayClass)

		[instruction error - managed method being called is null]

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.Networked> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.Networked>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Networked_0 = constant13
		this._ComponentDataFromEntity_Networked_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_NetworkId_1 = constant15
		this._ComponentDataFromEntity_NetworkId_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.LogEntitySpawnNetworkSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


