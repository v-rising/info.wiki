Type: <>c__DisplayClass_JumpFromCliffsTriggerJob


	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsTriggerJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.JumpFromCliffs& jumpFromCliffs, Unity.Transforms.Translation& translation, ProjectM.Velocity& velocity, ProjectM.MapCollision& mapCollision, ProjectM.IsSpellControlled& isSpellControlled, ProjectM.EntityInput& entityInput)
		System.Int64 local8 = 0x26C0
		ulong local9 = 0
		System.Int64 local10 = 0xC20
		ulong local11 = 0
		ulong local12 = 0
		System.Int64 local13 = 0xC20

		if (jumpFromCliffs.IsInJump == local11)
		    ProjectM.ModifiableBool local14 = jumpFromCliffs.AllowJump
		    ulong local15 = 0

		    System.Boolean local16 = ProjectM.ModifiableBool.op_Implicit(local14) //(ModifiableBool e)

		    if (local16 == False)
		        System.Int32 16 = 16
		        ulong local17 = 0

		        System.Boolean local18 = local14.IsInputPressed(16) //(InputFlag flag)

		        if (local18 == False)
                    goto INSN_180AB1405
                endif
		    endif
            
		    ProjectM.ModifiableBool local19 = jumpFromCliffs.BlockJump
		    ulong local20 = 0

		    System.Boolean local21 = ProjectM.ModifiableBool.op_Implicit(local19) //(ModifiableBool e)

		    if (local21 != False)
                goto INSN_180AB1405
            endif

		    System.Boolean local22 = .HasComponent(entity) //(Entity entity)

		    if (local22 == False)
                goto INSN_180AB0C18
            endif
		      = local22.
		    this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant30
		      = local22.
		    this._ComponentDataFromEntity_AbilityBar_Shared_0 = 
		      = local22.
		    this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant30
		      = local22.
		    this._ComponentDataFromEntity_AbilityBar_Shared_0 = 
		      = local22.
		    this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant30
		      = local22.
		    this._ComponentDataFromEntity_AbilityBar_Shared_0 = 
		      = local22.
		    this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant30
		      = local22.
		    this._ComponentDataFromEntity_AbilityBar_Shared_0 = 
		      = local22.
		      = local22.
		    this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant30
		    this._ComponentDataFromEntity_AbilityBar_Shared_0 = 
		    this._ComponentDataFromEntity_AbilityBar_Shared_0 = local22

		    if (local22 == False)
                goto INSN_180AB13FD
            endif

		    INSN_180AB0C18:

		    System.Boolean local23 = .HasComponent(entity) //(Entity entity)

		    if (local23 == False)
                goto INSN_180AB0CAA
            endif

		    T local24 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (local24 == 0)
                goto INSN_180AB13FD
            endif

		    INSN_180AB0CAA:

		    System.Boolean local25 = .HasComponent(entity) //(Entity entity)

		    if (local25 == False)
                goto INSN_180AB0CE5
            endif

		    ProjectM.IsSpellControlled local26 = .Item

		    if (local26 != 0)
                goto INSN_180AB13FD
            endif

		    INSN_180AB0CE5:
		      = translation.
		    ulong local27 = 0

		    if (local26 != 0)
                goto INSN_180AB0DD1
            endif

		    INSN_180AB0DD1:
		    ulong local28 = 0

		    Unity.Mathematics.float2 local29 = Unity.Mathematics.math.normalizesafe()
		    ulong local30 = 0

		    System.Single local31 = Unity.Mathematics.math.distance()
		    ulong local32 = 0

		    System.Single local33 = Unity.Mathematics.math.min(local31, 10) //(Single x, Single y)
		    ulong local34 = 0

		    System.Boolean local35 = this.HasComponent(entity) //(Entity entity)

		    if (local35 == False)
                goto INSN_180AB0E7D
            endif

		    ProjectM.Network.Latency local36 = this.Item

		    INSN_180AB0E7D:
		    ProjectM.Tiles.TileMapCollisionMath/MapData local37 = this.mapData
		    this.getLatency = local37
		      = this.
		    System.Single local39 =  * this.deltaTime
		    System.Single local40 =  * this.deltaTime
		    System.Single local41 = local39 * 3
		    System.Single local42 = local40 * 3
		    Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local43 = this.mapData._GetTileCollision
		    this. = local43



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsTriggerJob
	System.Void ReadFromDisplayClass(ProjectM.JumpFromCliffsTriggerSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.Latency> local2 = displayClass.getLatency
		System.Single local3 = displayClass.deltaTime
		Unity.Entities.LookupCache local4 = displayClass.getLatency.m_Cache
		this.deltaTime = local3
		this.getLatency = local2
		ProjectM.Tiles.TileMapCollisionMath/MapData local5 = displayClass.mapData
		this. = local4
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkTileCollision> local6 = displayClass.mapData._GetTileCollision
		this.mapData = local5
		  = displayClass.
		this.mapData._GetTileCollision = local6



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsTriggerJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.JumpFromCliffsTriggerSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsTriggerJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.MapCollision> runtime_mapCollision = runtimes.runtime_mapCollision
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsTriggerJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.JumpFromCliffsTriggerSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsTriggerJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.JumpFromCliffs jumpFromCliffs = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.Velocity velocity = .For(local5) //(Int32 i)

		    ProjectM.MapCollision mapCollision = .For(local5) //(Int32 i)

		    ProjectM.IsSpellControlled isSpellControlled = .For(local5) //(Int32 i)

		    ProjectM.EntityInput entityInput = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsTriggerSystem/ProjectM.<>c__DisplayClass_JumpFromCliffsTriggerJob
	System.Void ScheduleTimeInitialize(ProjectM.JumpFromCliffsTriggerSystem componentSystem, ProjectM.JumpFromCliffsTriggerSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(JumpFromCliffsTriggerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant16
		this._ComponentDataFromEntity_AbilityBar_Shared_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Movement>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Movement_1 = constant20
		this._ComponentDataFromEntity_Movement_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.IsSpellControlled>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_IsSpellControlled_2 = constant24
		this._ComponentDataFromEntity_IsSpellControlled_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.JumpFromCliffsTravelBuff> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.JumpFromCliffsTravelBuff>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_JumpFromCliffsTravelBuff_3 = constant28
		this._ComponentDataFromEntity_JumpFromCliffsTravelBuff_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TravelBuff> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.TravelBuff>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_TravelBuff_4 = constant30
		this._ComponentDataFromEntity_TravelBuff_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()


