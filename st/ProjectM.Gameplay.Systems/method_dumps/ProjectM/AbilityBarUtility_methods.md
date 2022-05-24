Type: AbilityBarUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBarUtility
	static System.Void StartCast(EntityCommandBufferSafe commandBuffer, Unity.Entities.EntityManager& entityManager, Unity.Entities.Entity character, Unity.Entities.Entity groupEntity, Unity.Entities.Entity abilityEntity, System.Int32 startCastedCounter, System.Double serverTime, Unity.Entities.Entity abilityCastStartedEvent, ProjectM.DebugData debugData)
		ulong local9 = 0

		commandBuffer.AddComponent<ProjectM.AbilityIsCastingState>()

		ProjectM.AbilityState componentData = commandBuffer.GetComponentData<ProjectM.AbilityState>()

		entityManager.SetComponentData<ProjectM.AbilityState>()

		Unity.Entities.Entity entity = commandBuffer.Instantiate()

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		ProjectM.AbilitySystemDebug/Data data = .Data

		if (constant25 != local9)

		    if (data == 0)
		    else
		    endif
            

		    System.String string = System.String.Format("Client CastStartedThisFrame. Frame: {0} StartCastCounter: {1} isCastingState.Ability: {2}", data, data, data) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.Log(string) //(Object message)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBarUtility
	static System.Void Interrupt(EntityCommandBufferSafe commandBuffer, ProjectM.AbilityBar_Shared& abilityBar, Unity.Entities.Entity character, System.Double serverTime, Unity.Entities.Entity abilityCastInterruptedEvent, Unity.Entities.Entity abilityCastEndedEvent, Unity.Entities.Entity abilityPostCastEndedEvent, ProjectM.DebugData debugData)

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		ProjectM.AbilitySystemDebug/Data data = .Data

		if (constant26 != 0)

		    System.Boolean isPreCasting = abilityBar.IsPreCasting(serverTime) //(Double serverTime)

		    if (abilityBar != 0)
                goto INSN_181217A4B
            endif
		    System.Object[] local15 = new System.Object[4]

		    if (local15 != 0)

		        if (local15 == 0)
                    goto INSN_181217D08
                endif
		    endif
            
		    local15[0] = local15
		    System.Int32 castStartedCounter = abilityBar.CastStartedCounter

		    if (castStartedCounter == 0)
                goto INSN_18121786A
            endif

		    if (castStartedCounter == 0)
                goto INSN_181217D28
            endif

		    INSN_18121786A:
		    local15[1] = castStartedCounter

		    if (castStartedCounter == 0)
                goto INSN_1812178BB
            endif

		    if (castStartedCounter == 0)
                goto INSN_181217D48
            endif

		    INSN_1812178BB:
		    local15[2] = castStartedCounter

		    if (castStartedCounter == 0)
                goto INSN_181217908
            endif

		    if (castStartedCounter == 0)
                goto INSN_181217D68
            endif

		    INSN_181217908:
		    local15[3] = castStartedCounter

		    System.String string = System.String.Format("Server AbilityInterrupted. Frame: {0} CastStartedCounter: {1} isPreCasting: {2} castAbility: {3}", local15) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string) //(Object message)
		endif
        
		System.Int32 castStartedCounter2 = abilityBar.CastStartedCounter
		abilityBar.CastCompletedCounter = castStartedCounter2

		Unity.Entities.Entity entity = commandBuffer.Instantiate()

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		System.Boolean isPreCasting2 = abilityBar.IsPreCasting(serverTime) //(Double serverTime)

		if (isPreCasting2 != False)
            goto INSN_181217BA4
        endif

		Unity.Entities.Entity entity2 = commandBuffer.Instantiate(entity) //(Entity e)
		ulong local28 = 0

		commandBuffer.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181217A4B:
		  = new [0]

		if (local28 == 0)
            goto INSN_181217A8F
        endif

		if (local28 == 0)
            goto INSN_181217D8E
        endif

		INSN_181217A8F:
		System.Int32 32 = 32

		if (local31 == 0)
            goto INSN_181217AE0
        endif

		if (local31 == 0)
            goto INSN_181217DAE
        endif

		INSN_181217AE0:
		System.Int32 40 = 40

		if (local32 == False)
            goto INSN_181217B31
        endif

		if (local32 == False)
            goto INSN_181217DCE
        endif

		INSN_181217B31:
		System.Int32 48 = 48

		if (local33 == 0)
            goto INSN_181217B7E
        endif

		if (local33 == 0)
            goto INSN_181217DEE
        endif

		INSN_181217B7E:
		System.Int32 56 = 56

		INSN_181217BA4:

		Unity.Entities.Entity entity3 = .Instantiate(local33) //(Entity e)
		ulong local35 = 0

		commandBuffer.AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		[instruction error - managed method being called is null]

		commandBuffer.RemoveComponent<ProjectM.AbilityIsCastingState>(syncedEntityOrNull) //(Entity e)
		ulong local37 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local39 = 0
		  = local35.
		abilityBar.CastGroup._Entity.Version = local35

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local41 = 0
		  = local35.
		abilityBar.CastAbility._Entity.Version = local35

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local43 = 0
		  = local35.
		abilityBar.PreviousCastGroup._Entity.Version = local35

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		  = local35.
		abilityBar.PreviousCastAbility._Entity.Version = local35
		return

		INSN_181217D08:

		INSN_181217D28:

		INSN_181217D48:

		INSN_181217D68:

		INSN_181217D8E:

		INSN_181217DAE:

		INSN_181217DCE:

		INSN_181217DEE:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBarUtility
	static System.Void Update(Unity.Entities.Entity abilityGroup, EntityCommandBufferSafe commandBuffer, ProjectM.AbilityBar_Shared& abilityBar, ProjectM.AbilityIsCastingState& isCastingState, System.Double serverTime, System.Boolean serverHasAcked, System.Boolean isClient, System.Int32 currentFrame, System.Int32& castStartedCounter, System.Int32& castCompletedCounter, Unity.Entities.Entity abilityCastFinishedEvent, Unity.Entities.Entity abilityCastEndedEvent, Unity.Entities.Entity abilityPostCastFinishedEvent, Unity.Entities.Entity abilityPostCastEndedEvent)
		ProjectM.AbilityCastingState lastFrameState = isCastingState.LastFrameState

		System.Boolean isPreCasting = abilityBar.IsPreCasting()

		if (isPreCasting != False)
		    System.Boolean local18 = lastFrameState == 2
		else
		    System.Boolean local19 = lastFrameState == 2

		    if (lastFrameState != 2)
		    else

		        System.Boolean isPostCasting = abilityBar.IsPostCasting()
		    endif
            

		    if ( != 0)
                goto INSN_181218261
            endif

		    if (isPostCasting != False)
                goto INSN_18121825A
            endif

		    INSN_18121825A:

		    INSN_181218261:
		    isCastingState.ThisFrameState = 2

		    if (local19 == False)
                goto INSN_181218277
            endif
		    System.Boolean local22 = 2 == 3

		    INSN_181218277:
		    ProjectM.AbilityCastingState lastFrameState2 = isCastingState.LastFrameState

		    if (local22 == False)
                goto INSN_181218541
            endif

		    ProjectM.AbilitySystemDebug/Data data = .Data

		    if (constant44 == 0)
                goto INSN_181218541
            endif
		    System.Object[] local27 = new System.Object[6]

		    if (local19 != False)
                goto INSN_1812185FB
            endif

		    if (local27 == 0)
                goto INSN_18121835E
            endif

		    if (local27 == 0)
                goto INSN_181219218
            endif

		    INSN_18121835E:
		    local27[0] = local27

		    if (local27 == 0)
                goto INSN_1812183AB
            endif

		    if (local27 == 0)
                goto INSN_181219238
            endif

		    INSN_1812183AB:
		    local27[1] = local27

		    if (local27 == 0)
                goto INSN_1812183FA
            endif

		    if (local27 == 0)
                goto INSN_181219258
            endif

		    INSN_1812183FA:
		    local27[2] = local27
		    System.Int32 startCastCounter = isCastingState.StartCastCounter

		    if (startCastCounter == 0)
                goto INSN_18121844A
            endif

		    if (startCastCounter == 0)
                goto INSN_181219278
            endif

		    INSN_18121844A:
		    local27[3] = startCastCounter

		    if (startCastCounter == 0)
                goto INSN_181218497
            endif

		    if (startCastCounter == 0)
                goto INSN_181219298
            endif

		    INSN_181218497:
		    local27[4] = startCastCounter
		    Unity.Entities.Entity ability = isCastingState.Ability

		    if (ability == 0)
                goto INSN_1812184E7
            endif

		    if (ability == 0)
                goto INSN_1812192B8
            endif

		    INSN_1812184E7:
		    local27[5] = ability

		    System.String string = System.String.Format("Server PostCastStartedThisFrame. Frame: {0} ThisFrameState: {1} LastFrameState: {2} StartCastCounter: {3} isPreCasting: {4} isCastingState.Ability: {5}", local27) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string) //(Object message)

		    INSN_181218541:

		    ProjectM.AbilitySystemDebug/Data data2 = .Data

		    if (constant102 == 0)
                goto INSN_1812189BD
            endif
		    ProjectM.AbilityCastingState thisFrameState = isCastingState.ThisFrameState
		    System.Object[] local36 = new System.Object[6]

		    if (string != 0)
                goto INSN_181218B6C
            endif

		    if (local36 == 0)
                goto INSN_1812187DE
            endif

		    if (local36 == 0)
                goto INSN_1812192D8
            endif

		    INSN_1812185FB:

		    if (local36 == 0)
                goto INSN_181218630
            endif

		    if (local36 == 0)
                goto INSN_1812192EE
            endif

		    INSN_181218630:
		    local36[0] = local36

		    if (local36 == 0)
                goto INSN_18121867D
            endif

		    if (local36 == 0)
                goto INSN_18121930E
            endif

		    INSN_18121867D:
		    local36[1] = local36

		    if (local36 == 0)
                goto INSN_1812186CC
            endif

		    if (local36 == 0)
                goto INSN_18121932E
            endif

		    INSN_1812186CC:
		    local36[2] = local36
		    System.Int32 startCastCounter2 = isCastingState.StartCastCounter

		    if (startCastCounter2 == 0)
                goto INSN_18121871C
            endif

		    if (startCastCounter2 == 0)
                goto INSN_18121934E
            endif

		    INSN_18121871C:
		    local36[3] = startCastCounter2

		    if (startCastCounter2 == 0)
                goto INSN_181218769
            endif

		    if (startCastCounter2 == 0)
                goto INSN_18121936E
            endif

		    INSN_181218769:
		    local36[4] = startCastCounter2
		    Unity.Entities.Entity ability2 = isCastingState.Ability

		    if (ability2 == 0)
                goto INSN_1812187B9
            endif

		    if (ability2 == 0)
                goto INSN_18121938E
            endif

		    INSN_1812187B9:
		    local36[5] = ability2

		    INSN_1812187DE:
		    local36[0] = ability2

		    if (ability2 == 0)
                goto INSN_18121882B
            endif

		    if (ability2 == 0)
                goto INSN_1812193C4
            endif

		    INSN_18121882B:
		    local36[1] = ability2

		    if (ability2 == 0)
                goto INSN_18121887A
            endif

		    if (ability2 == 0)
                goto INSN_1812193E4
            endif

		    INSN_18121887A:
		    local36[2] = ability2
		    System.Int32 startCastCounter3 = isCastingState.StartCastCounter

		    if (startCastCounter3 == 0)
                goto INSN_1812188CA
            endif

		    if (startCastCounter3 == 0)
                goto INSN_181219404
            endif

		    INSN_1812188CA:
		    local36[3] = startCastCounter3

		    if (startCastCounter3 == 0)
                goto INSN_181218917
            endif

		    if (startCastCounter3 == 0)
                goto INSN_181219424
            endif

		    INSN_181218917:
		    local36[4] = startCastCounter3
		    Unity.Entities.Entity ability3 = isCastingState.Ability

		    if (ability3 == 0)
                goto INSN_181218967
            endif

		    if (ability3 == 0)
                goto INSN_181219444
            endif

		    INSN_181218967:
		    local36[5] = ability3

		    System.String string2 = System.String.Format("Server CastFinished. Frame: {0} ThisFrameState: {1} LastFrameState: {2} StartCastCounter: {3} isPreCasting: {4} isCastingState.Ability: {5}", local36) //(String format, Object[] args)
		    ulong local43 = 0

		    UnityEngine.Debug.Log(string2) //(Object message)

		    INSN_1812189BD:
		    string2. = constant187

		    Unity.Entities.Entity entity = thisFrameState.Instantiate(local43) //(Entity e)

		    thisFrameState.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity entity2 = thisFrameState.Instantiate(entity) //(Entity e)

		    thisFrameState.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		    [instruction error - managed method being called is null]

		    ProjectM.AbilitySystemDebug/Data data3 = .Data

		    if (constant202 == 0)
                goto INSN_181218F27
            endif
		    System.Object[] local55 = new System.Object[6]

		    if (local55 == 0)
                goto INSN_181218D48
            endif

		    if (local55 == 0)
                goto INSN_181219464
            endif

		    INSN_181218B6C:

		    if (local55 == 0)
                goto INSN_181218B9A
            endif

		    if (local55 == 0)
                goto INSN_18121947A
            endif

		    INSN_181218B9A:
		    local55[0] = local55

		    if (local55 == 0)
                goto INSN_181218BE7
            endif

		    if (local55 == 0)
                goto INSN_18121949A
            endif

		    INSN_181218BE7:
		    local55[1] = local55

		    if (local55 == 0)
                goto INSN_181218C36
            endif

		    if (local55 == 0)
                goto INSN_1812194BA
            endif

		    INSN_181218C36:
		    local55[2] = local55
		    System.Int32 startCastCounter4 = isCastingState.StartCastCounter

		    if (startCastCounter4 == 0)
                goto INSN_181218C86
            endif

		    if (startCastCounter4 == 0)
                goto INSN_1812194DA
            endif

		    INSN_181218C86:
		    local55[3] = startCastCounter4

		    if (startCastCounter4 == 0)
                goto INSN_181218CD3
            endif

		    if (startCastCounter4 == 0)
                goto INSN_1812194FA
            endif

		    INSN_181218CD3:
		    local55[4] = startCastCounter4
		    Unity.Entities.Entity ability4 = isCastingState.Ability

		    if (ability4 == 0)
                goto INSN_181218D23
            endif

		    if (ability4 == 0)
                goto INSN_18121951A
            endif

		    INSN_181218D23:
		    local55[5] = ability4

		    INSN_181218D48:
		    local55[0] = ability4

		    if (ability4 == 0)
                goto INSN_181218D95
            endif

		    if (ability4 == 0)
                goto INSN_181219550
            endif

		    INSN_181218D95:
		    local55[1] = ability4

		    if (ability4 == 0)
                goto INSN_181218DE4
            endif

		    if (ability4 == 0)
                goto INSN_181219570
            endif

		    INSN_181218DE4:
		    local55[2] = ability4
		    System.Int32 startCastCounter5 = isCastingState.StartCastCounter

		    if (startCastCounter5 == 0)
                goto INSN_181218E34
            endif

		    if (startCastCounter5 == 0)
                goto INSN_181219590
            endif

		    INSN_181218E34:
		    local55[3] = startCastCounter5

		    if (startCastCounter5 == 0)
                goto INSN_181218E81
            endif

		    if (startCastCounter5 == 0)
                goto INSN_1812195B0
            endif

		    INSN_181218E81:
		    local55[4] = startCastCounter5
		    Unity.Entities.Entity ability5 = isCastingState.Ability

		    if (ability5 == 0)
                goto INSN_181218ED1
            endif

		    if (ability5 == 0)
                goto INSN_1812195D0
            endif

		    INSN_181218ED1:
		    local55[5] = ability5

		    System.String string3 = System.String.Format("Server PostCastFinished. Frame: {0} ThisFrameState: {1} LastFrameState: {2} StartCastCounter: {3} isPreCasting: {4} isCastingState.Ability: {5}", local55) //(String format, Object[] args)
		    ulong local62 = 0

		    UnityEngine.Debug.Log(string3) //(Object message)

		    INSN_181218F27:

		    Unity.Entities.Entity entity3 = string3.Instantiate(local62) //(Entity e)

		    string3.AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity entity4 = string3.Instantiate(entity3) //(Entity e)

		    string3.AssertEntitySpawnedWithinECB(entity4) //(Entity entity)

		    [instruction error - managed method being called is null]
		    string3. = constant293
		    //UNKNOWN CLASS OFFSET READ HERE
		    string3. = constant293
		    return

		    if (SetComponent == 0)
                goto INSN_181219064
            endif

		    if (constant293 == 0)
                goto INSN_1812195F6
            endif

		    INSN_181219064:

		    if (constant293 == 0)
                goto INSN_1812190B1
            endif

		    if (constant293 == 0)
                goto INSN_181219616
            endif

		    INSN_1812190B1:

		    if (constant293 == 0)
                goto INSN_181219100
            endif

		    if (constant293 == 0)
                goto INSN_181219636
            endif

		    INSN_181219100:
		    System.Int32 startCastCounter6 = isCastingState.StartCastCounter

		    if (startCastCounter6 == 0)
                goto INSN_181219150
            endif

		    if (startCastCounter6 == 0)
                goto INSN_181219656
            endif

		    INSN_181219150:
		    startCastCounter6.m_value = startCastCounter6

		    if (startCastCounter6 == 0)
                goto INSN_18121919D
            endif

		    if (startCastCounter6 == 0)
                goto INSN_181219676
            endif

		    INSN_18121919D:
		    startCastCounter6.m_value = startCastCounter6
		    Unity.Entities.Entity ability6 = isCastingState.Ability

		    if (ability6 == 0)
                goto INSN_1812191ED
            endif

		    if (ability6 == 0)
                goto INSN_181219696
            endif

		    INSN_1812191ED:
		    ability6.Index = ability6
		    throw new System.NullReferenceException()

		    INSN_181219218:

		    INSN_181219238:

		    INSN_181219258:

		    INSN_181219278:

		    INSN_181219298:

		    INSN_1812192B8:

		    INSN_1812192D8:

		    INSN_1812192EE:

		    INSN_18121930E:

		    INSN_18121932E:

		    INSN_18121934E:

		    INSN_18121936E:

		    INSN_18121938E:

		    INSN_1812193C4:

		    INSN_1812193E4:

		    INSN_181219404:

		    INSN_181219424:

		    INSN_181219444:

		    INSN_181219464:

		    INSN_18121947A:

		    INSN_18121949A:

		    INSN_1812194BA:

		    INSN_1812194DA:

		    INSN_1812194FA:

		    INSN_18121951A:

		    INSN_181219550:

		    INSN_181219570:

		    INSN_181219590:

		    INSN_1812195B0:

		    INSN_1812195D0:

		    INSN_1812195F6:

		    INSN_181219616:

		    INSN_181219636:

		    INSN_181219656:

		    INSN_181219676:

		    INSN_181219696:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBarUtility
	static System.Void EndCast(Unity.Entities.Entity abilityGroup, EntityCommandBufferSafe commandBuffer, ProjectM.AbilityBar_Shared& abilityBar)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local5 = 0
		abilityBar.CastGroup._Entity.Version = NetworkedEntity

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		abilityBar.CastAbility._Entity.Version = NetworkedEntity

		commandBuffer.RemoveComponent<ProjectM.AbilityIsCastingState>(abilityGroup) //(Entity e)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBarUtility
	static System.Void DestroyEvents(Unity.Entities.EntityManager entityManager, Unity.Entities.EntityQuery removeAbilityCastStartedEventQuery, Unity.Entities.EntityQuery removeAbilityCastFinishedEventQuery, Unity.Entities.EntityQuery removeAbilityPostCastFinishedEventQuery, Unity.Entities.EntityQuery removeAbilityCastEndedEventQuery, Unity.Entities.EntityQuery removeAbilityPostCastEndedEventQuery, Unity.Entities.EntityQuery removeAbilityInterruptedEventQuery)

		System.Boolean isEmptyIgnoreFilter = removeAbilityCastStartedEventQuery.IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    .DestroyEntity()
		endif
        

		System.Boolean isEmptyIgnoreFilter2 = removeAbilityCastFinishedEventQuery.IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter2 != False)
            goto INSN_1812174BD
        endif

		.DestroyEntity()

		INSN_1812174BD:

		System.Boolean isEmptyIgnoreFilter3 = removeAbilityPostCastFinishedEventQuery.IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter3 != False)
            goto INSN_1812174E5
        endif

		.DestroyEntity()

		INSN_1812174E5:

		System.Boolean isEmptyIgnoreFilter4 = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter4 != False)
            goto INSN_181217512
        endif

		.DestroyEntity()

		INSN_181217512:

		System.Boolean isEmptyIgnoreFilter5 = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter5 != False)
            goto INSN_18121753F
        endif

		.DestroyEntity()

		INSN_18121753F:

		System.Boolean isEmptyIgnoreFilter6 = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter6 != False)
            goto INSN_18121756C
        endif

		.DestroyEntity()

		INSN_18121756C:
		return


