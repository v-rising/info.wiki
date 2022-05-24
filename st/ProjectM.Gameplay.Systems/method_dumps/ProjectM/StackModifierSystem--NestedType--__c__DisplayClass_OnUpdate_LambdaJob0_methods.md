Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.StackModifierSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Buff_StacksIncreaseEvent& stacksIncreaseEvent)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        ProjectM.LifeTime item = this.Item

		        ProjectM.StackLifeTimeModifier item2 = .Item
		          =  * .
		          =  * .

		        this.set_Item()
		    endif
            

		    System.Boolean boolean3 = .HasComponent()

		    if (boolean3 == False)
                goto INSN_18071C080
            endif

		    System.Boolean boolean4 = .HasComponent()

		    if (boolean4 == False)
                goto INSN_18071C080
            endif

		    ProjectM.AmplifyBuff item3 = .Item

		    ProjectM.AmplifyStackModifier item4 = .Item
		      =  * .
		      =  * .

		    .set_Item()

		    INSN_18071C080:

		    System.Boolean boolean5 = .HasComponent()

		    if (boolean5 == False)
                goto INSN_18071C1CD
            endif

		    T item5 = .Item
		      = .

		    System.Boolean boolean6 = .HasComponent()

		    if (boolean6 == False)
                goto INSN_18071C13B
            endif

		    ProjectM.AbsorbStackModifier item6 = .Item
		      =  * .
		      =  * .

		    INSN_18071C13B:

		    System.Boolean boolean7 = .HasComponent()

		    if (boolean7 == False)
                goto INSN_18071C1A3
            endif

		    ProjectM.AbsorbCapStackModifier item7 = .Item

		    INSN_18071C1A3:

		    .set_Item()

		    INSN_18071C1CD:

		    System.Boolean boolean8 = .HasComponent()

		    if (boolean8 == False)
                goto INSN_18071C2A7
            endif

		    System.Boolean boolean9 = .HasComponent()

		    if (boolean9 == False)
                goto INSN_18071C2A7
            endif

		    T item8 = .Item

		    ProjectM.MovementSpeedStackModifier item9 = .Item
		      =  * .

		    .set_Item()

		    INSN_18071C2A7:

		    System.Boolean boolean10 = .HasComponent()

		    if (boolean10 == False)
                goto INSN_18071C352
            endif

		    System.Boolean boolean11 = .HasComponent()

		    if (boolean11 == False)
                goto INSN_18071C352
            endif

		    ProjectM.WeakenBuff item10 = .Item

		    ProjectM.WeakenStackModifier item11 = .Item
		    System.Int32 newStacks = stacksIncreaseEvent.NewStacks
		      =  * .
		      =  * .

		    .set_Item()

		    INSN_18071C352:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.StackModifierSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.StackModifierSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StackModifierSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.StackModifierSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Buff_StacksIncreaseEvent buff_StacksIncreaseEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StackModifierSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.StackModifierSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(StackModifierSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.LifeTime>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_LifeTime_0 = constant21
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.StackLifeTimeModifier> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.StackLifeTimeModifier>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_StackLifeTimeModifier_1 = constant24
		this._ComponentDataFromEntity_StackLifeTimeModifier_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AmplifyBuff> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.AmplifyBuff>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_AmplifyBuff_2 = constant28
		this._ComponentDataFromEntity_AmplifyBuff_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AmplifyStackModifier> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.AmplifyStackModifier>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_AmplifyStackModifier_3 = constant31
		this._ComponentDataFromEntity_AmplifyStackModifier_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbsorbBuff> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.AbsorbBuff>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_AbsorbBuff_4 = constant35
		this._ComponentDataFromEntity_AbsorbBuff_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbsorbStackModifier> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.AbsorbStackModifier>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_AbsorbStackModifier_5 = constant39
		this._ComponentDataFromEntity_AbsorbStackModifier_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbsorbCapStackModifier> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.AbsorbCapStackModifier>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_AbsorbCapStackModifier_6 = constant42
		this._ComponentDataFromEntity_AbsorbCapStackModifier_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ModifyMovementSpeedBuff> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.ModifyMovementSpeedBuff>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_ModifyMovementSpeedBuff_7 = constant46
		this._ComponentDataFromEntity_ModifyMovementSpeedBuff_7.m_Cache = m_Cache8

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MovementSpeedStackModifier> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.MovementSpeedStackModifier>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache
		this._ComponentDataFromEntity_MovementSpeedStackModifier_8 = constant47
		this._ComponentDataFromEntity_MovementSpeedStackModifier_8.m_Cache = m_Cache9

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.WeakenBuff> componentDataFromEntity10 = .GetComponentDataFromEntity<ProjectM.WeakenBuff>()
		Unity.Entities.LookupCache m_Cache10 = componentDataFromEntity10.m_Cache
		this._ComponentDataFromEntity_WeakenBuff_9 = constant53
		this._ComponentDataFromEntity_WeakenBuff_9.m_Cache = m_Cache10

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.WeakenStackModifier> componentDataFromEntity11 = .GetComponentDataFromEntity<ProjectM.WeakenStackModifier>()
		Unity.Entities.LookupCache m_Cache11 = componentDataFromEntity11.m_Cache
		this._ComponentDataFromEntity_WeakenStackModifier_10 = constant55
		this._ComponentDataFromEntity_WeakenStackModifier_10.m_Cache = m_Cache11
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StackModifierSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.StackModifierSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000033E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StackModifierSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.StackModifierSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.StackModifierSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.StackModifierSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


