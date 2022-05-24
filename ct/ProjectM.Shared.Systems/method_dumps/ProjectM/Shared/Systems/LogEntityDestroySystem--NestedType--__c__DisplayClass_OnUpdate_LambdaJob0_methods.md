Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntityDestroySystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity)

		if (constant16 != 0)

		    System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		    if (boolean == False)
                goto INSN_1827A36DF
            endif
		endif
        
		System.Int32 -1 = 4294967295

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1827A3311
        endif

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		if (boolean2 != False)
            goto INSN_1827A3232
        endif
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		if (boolean2 != False)
            goto INSN_1827A3291
        endif

		System.String string = .ToString()

		System.String string2 = .ToString()

		INSN_1827A3311:

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1827A333E
        endif

		ProjectM.Network.NetworkId item2 = .Item

		INSN_1827A333E:
		System.Int64 local15 = 10
		System.Object[] local16 = new System.Object[10]
		ProjectM.Shared.Systems.LogEntityDestroySystem <>4__this = this.<>4__this

		Unity.Entities.World world = <>4__this.World
		System.String Name = world.<Name>k__BackingField

		if (Name == 0)
            goto INSN_1827A33A1
        endif

		if (world == 0)
            goto INSN_1827A36EF
        endif

		INSN_1827A33A1:
		local16[0] = Name
		System.Int32 currentFrame = this.currentFrame

		if (currentFrame == 0)
            goto INSN_1827A33F8
        endif

		if (currentFrame == 0)
            goto INSN_1827A370F
        endif

		INSN_1827A33F8:
		local16[1] = currentFrame

		if (currentFrame == 0)
            goto INSN_1827A344D
        endif

		if (currentFrame == 0)
            goto INSN_1827A372F
        endif

		INSN_1827A344D:
		local16[2] = currentFrame
		ProjectM.Shared.Systems.LogEntityDestroySystem <>4__this2 = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this2.EntityManager

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, entity) //(EntityManager entityManager, Entity entity)

		if (debugName == 0)
            goto INSN_1827A34A8
        endif

		if (debugName == 0)
            goto INSN_1827A374F
        endif

		INSN_1827A34A8:
		local16[3] = debugName

		if (debugName == 0)
            goto INSN_1827A34F7
        endif

		if (debugName == 0)
            goto INSN_1827A376F
        endif

		INSN_1827A34F7:
		local16[4] = debugName

		if (debugName == 0)
            goto INSN_1827A3545
        endif

		if (debugName == 0)
            goto INSN_1827A378F
        endif

		INSN_1827A3545:
		local16[5] = debugName

		if (debugName == 0)
            goto INSN_1827A359E
        endif

		if (debugName == 0)
            goto INSN_1827A37AF
        endif

		INSN_1827A359E:
		local16[6] = debugName

		if (string == 0)
            goto INSN_1827A35D4
        endif

		if (debugName == 0)
            goto INSN_1827A37CF
        endif

		INSN_1827A35D4:
		local16[7] = string

		if (debugName == 0)
            goto INSN_1827A3623
        endif

		if (debugName == 0)
            goto INSN_1827A37EF
        endif

		INSN_1827A3623:
		local16[8] = debugName

		if (string2 == 0)
            goto INSN_1827A3659
        endif

		if (debugName == 0)
            goto INSN_1827A380F
        endif

		INSN_1827A3659:
		local16[9] = string2

		System.String string3 = System.String.Format("{0} ENTITY_DESTROYED  (f: {1}, t: {2}): {3} ({4}) NetworkId: {5}:{6} Caller: {7}({8}) {9}", local16) //(String format, Object[] args)

		UnityEngine.Debug.Log(string3) //(Object message)

		INSN_1827A36DF:
		return
		throw new System.NullReferenceException()

		INSN_1827A36EF:

		INSN_1827A370F:

		INSN_1827A372F:

		INSN_1827A374F:

		INSN_1827A376F:

		INSN_1827A378F:

		INSN_1827A37AF:

		INSN_1827A37CF:

		INSN_1827A37EF:

		INSN_1827A380F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntityDestroySystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.LogEntityDestroySystem/<>c__DisplayClass3_0& displayClass)
		this.onlyNetworked = constant1
		ProjectM.Shared.Systems.LogEntityDestroySystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Int32 currentFrame = displayClass.currentFrame
		this.currentFrame = currentFrame
		System.Double currentTime = displayClass.currentTime
		this.currentTime = currentTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntityDestroySystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.LogEntityDestroySystem/<>c__DisplayClass3_0& displayClass)
		displayClass.onlyNetworked = constant1
		ProjectM.Shared.Systems.LogEntityDestroySystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		System.Int32 currentFrame = this.currentFrame
		displayClass.currentFrame = currentFrame
		System.Double currentTime = this.currentTime
		displayClass.currentTime = currentTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntityDestroySystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		this._runtimes = local4

		this.IterateEntities(chunk, local4) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntityDestroySystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.LogEntityDestroySystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntityDestroySystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.LogEntityDestroySystem componentSystem, ProjectM.Shared.Systems.LogEntityDestroySystem/<>c__DisplayClass3_0& displayClass)

		[instruction error - managed method being called is null]

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.Networked> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.Networked>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Networked_0 = constant14
		this._ComponentDataFromEntity_Networked_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Destroy_Debug> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Destroy_Debug>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Destroy_Debug_1 = constant18
		this._ComponentDataFromEntity_Destroy_Debug_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_NetworkId_2 = constant20
		this._ComponentDataFromEntity_NetworkId_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.LogEntityDestroySystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.LogEntityDestroySystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.LogEntityDestroySystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.LogEntityDestroySystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


