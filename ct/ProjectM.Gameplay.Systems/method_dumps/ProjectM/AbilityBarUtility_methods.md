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
                goto INSN_182BE198B
            endif
		    System.Object[] local15 = new System.Object[4]

		    if (local15 != 0)

		        if (local15 == 0)
                    goto INSN_182BE1C48
                endif
		    endif
            
		    local15[0] = local15
		    System.Int32 castStartedCounter = abilityBar.CastStartedCounter

		    if (castStartedCounter == 0)
                goto INSN_182BE17AA
            endif

		    if (castStartedCounter == 0)
                goto INSN_182BE1C68
            endif

		    INSN_182BE17AA:
		    local15[1] = castStartedCounter

		    if (castStartedCounter == 0)
                goto INSN_182BE17FB
            endif

		    if (castStartedCounter == 0)
                goto INSN_182BE1C88
            endif

		    INSN_182BE17FB:
		    local15[2] = castStartedCounter

		    if (castStartedCounter == 0)
                goto INSN_182BE1848
            endif

		    if (castStartedCounter == 0)
                goto INSN_182BE1CA8
            endif

		    INSN_182BE1848:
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
            goto INSN_182BE1AE4
        endif

		Unity.Entities.Entity entity2 = commandBuffer.Instantiate(entity) //(Entity e)
		ulong local28 = 0

		commandBuffer.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_182BE198B:
		  = new [0]

		if (local28 == 0)
            goto INSN_182BE19CF
        endif

		if (local28 == 0)
            goto INSN_182BE1CCE
        endif

		INSN_182BE19CF:
		System.Int32 32 = 32

		if (local31 == 0)
            goto INSN_182BE1A20
        endif

		if (local31 == 0)
            goto INSN_182BE1CEE
        endif

		INSN_182BE1A20:
		System.Int32 40 = 40

		if (local32 == False)
            goto INSN_182BE1A71
        endif

		if (local32 == False)
            goto INSN_182BE1D0E
        endif

		INSN_182BE1A71:
		System.Int32 48 = 48

		if (local33 == 0)
            goto INSN_182BE1ABE
        endif

		if (local33 == 0)
            goto INSN_182BE1D2E
        endif

		INSN_182BE1ABE:
		System.Int32 56 = 56

		INSN_182BE1AE4:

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

		INSN_182BE1C48:

		INSN_182BE1C68:

		INSN_182BE1C88:

		INSN_182BE1CA8:

		INSN_182BE1CCE:

		INSN_182BE1CEE:

		INSN_182BE1D0E:

		INSN_182BE1D2E:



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
                goto INSN_182BE21A1
            endif

		    if (isPostCasting != False)
                goto INSN_182BE219A
            endif

		    INSN_182BE219A:

		    INSN_182BE21A1:
		    isCastingState.ThisFrameState = 2

		    if (local19 == False)
                goto INSN_182BE21B7
            endif
		    System.Boolean local22 = 2 == 3

		    INSN_182BE21B7:
		    ProjectM.AbilityCastingState lastFrameState2 = isCastingState.LastFrameState

		    if (local22 == False)
                goto INSN_182BE2481
            endif

		    ProjectM.AbilitySystemDebug/Data data = .Data

		    if (constant44 == 0)
                goto INSN_182BE2481
            endif
		    System.Object[] local27 = new System.Object[6]

		    if (local19 != False)
                goto INSN_182BE253B
            endif

		    if (local27 == 0)
                goto INSN_182BE229E
            endif

		    if (local27 == 0)
                goto INSN_182BE3158
            endif

		    INSN_182BE229E:
		    local27[0] = local27

		    if (local27 == 0)
                goto INSN_182BE22EB
            endif

		    if (local27 == 0)
                goto INSN_182BE3178
            endif

		    INSN_182BE22EB:
		    local27[1] = local27

		    if (local27 == 0)
                goto INSN_182BE233A
            endif

		    if (local27 == 0)
                goto INSN_182BE3198
            endif

		    INSN_182BE233A:
		    local27[2] = local27
		    System.Int32 startCastCounter = isCastingState.StartCastCounter

		    if (startCastCounter == 0)
                goto INSN_182BE238A
            endif

		    if (startCastCounter == 0)
                goto INSN_182BE31B8
            endif

		    INSN_182BE238A:
		    local27[3] = startCastCounter

		    if (startCastCounter == 0)
                goto INSN_182BE23D7
            endif

		    if (startCastCounter == 0)
                goto INSN_182BE31D8
            endif

		    INSN_182BE23D7:
		    local27[4] = startCastCounter
		    Unity.Entities.Entity ability = isCastingState.Ability

		    if (ability == 0)
                goto INSN_182BE2427
            endif

		    if (ability == 0)
                goto INSN_182BE31F8
            endif

		    INSN_182BE2427:
		    local27[5] = ability

		    System.String string = System.String.Format("Server PostCastStartedThisFrame. Frame: {0} ThisFrameState: {1} LastFrameState: {2} StartCastCounter: {3} isPreCasting: {4} isCastingState.Ability: {5}", local27) //(String format, Object[] args)

		    UnityEngine.Debug.Log(string) //(Object message)

		    INSN_182BE2481:

		    ProjectM.AbilitySystemDebug/Data data2 = .Data

		    if (constant102 == 0)
                goto INSN_182BE28FD
            endif
		    ProjectM.AbilityCastingState thisFrameState = isCastingState.ThisFrameState
		    System.Object[] local36 = new System.Object[6]

		    if (string != 0)
                goto INSN_182BE2AAC
            endif

		    if (local36 == 0)
                goto INSN_182BE271E
            endif

		    if (local36 == 0)
                goto INSN_182BE3218
            endif

		    INSN_182BE253B:

		    if (local36 == 0)
                goto INSN_182BE2570
            endif

		    if (local36 == 0)
                goto INSN_182BE322E
            endif

		    INSN_182BE2570:
		    local36[0] = local36

		    if (local36 == 0)
                goto INSN_182BE25BD
            endif

		    if (local36 == 0)
                goto INSN_182BE324E
            endif

		    INSN_182BE25BD:
		    local36[1] = local36

		    if (local36 == 0)
                goto INSN_182BE260C
            endif

		    if (local36 == 0)
                goto INSN_182BE326E
            endif

		    INSN_182BE260C:
		    local36[2] = local36
		    System.Int32 startCastCounter2 = isCastingState.StartCastCounter

		    if (startCastCounter2 == 0)
                goto INSN_182BE265C
            endif

		    if (startCastCounter2 == 0)
                goto INSN_182BE328E
            endif

		    INSN_182BE265C:
		    local36[3] = startCastCounter2

		    if (startCastCounter2 == 0)
                goto INSN_182BE26A9
            endif

		    if (startCastCounter2 == 0)
                goto INSN_182BE32AE
            endif

		    INSN_182BE26A9:
		    local36[4] = startCastCounter2
		    Unity.Entities.Entity ability2 = isCastingState.Ability

		    if (ability2 == 0)
                goto INSN_182BE26F9
            endif

		    if (ability2 == 0)
                goto INSN_182BE32CE
            endif

		    INSN_182BE26F9:
		    local36[5] = ability2

		    INSN_182BE271E:
		    local36[0] = ability2

		    if (ability2 == 0)
                goto INSN_182BE276B
            endif

		    if (ability2 == 0)
                goto INSN_182BE3304
            endif

		    INSN_182BE276B:
		    local36[1] = ability2

		    if (ability2 == 0)
                goto INSN_182BE27BA
            endif

		    if (ability2 == 0)
                goto INSN_182BE3324
            endif

		    INSN_182BE27BA:
		    local36[2] = ability2
		    System.Int32 startCastCounter3 = isCastingState.StartCastCounter

		    if (startCastCounter3 == 0)
                goto INSN_182BE280A
            endif

		    if (startCastCounter3 == 0)
                goto INSN_182BE3344
            endif

		    INSN_182BE280A:
		    local36[3] = startCastCounter3

		    if (startCastCounter3 == 0)
                goto INSN_182BE2857
            endif

		    if (startCastCounter3 == 0)
                goto INSN_182BE3364
            endif

		    INSN_182BE2857:
		    local36[4] = startCastCounter3
		    Unity.Entities.Entity ability3 = isCastingState.Ability

		    if (ability3 == 0)
                goto INSN_182BE28A7
            endif

		    if (ability3 == 0)
                goto INSN_182BE3384
            endif

		    INSN_182BE28A7:
		    local36[5] = ability3

		    System.String string2 = System.String.Format("Server CastFinished. Frame: {0} ThisFrameState: {1} LastFrameState: {2} StartCastCounter: {3} isPreCasting: {4} isCastingState.Ability: {5}", local36) //(String format, Object[] args)
		    ulong local43 = 0

		    UnityEngine.Debug.Log(string2) //(Object message)

		    INSN_182BE28FD:
		    string2. = constant187

		    Unity.Entities.Entity entity = thisFrameState.Instantiate(local43) //(Entity e)

		    thisFrameState.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity entity2 = thisFrameState.Instantiate(entity) //(Entity e)

		    thisFrameState.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		    [instruction error - managed method being called is null]

		    ProjectM.AbilitySystemDebug/Data data3 = .Data

		    if (constant202 == 0)
                goto INSN_182BE2E67
            endif
		    System.Object[] local55 = new System.Object[6]

		    if (local55 == 0)
                goto INSN_182BE2C88
            endif

		    if (local55 == 0)
                goto INSN_182BE33A4
            endif

		    INSN_182BE2AAC:

		    if (local55 == 0)
                goto INSN_182BE2ADA
            endif

		    if (local55 == 0)
                goto INSN_182BE33BA
            endif

		    INSN_182BE2ADA:
		    local55[0] = local55

		    if (local55 == 0)
                goto INSN_182BE2B27
            endif

		    if (local55 == 0)
                goto INSN_182BE33DA
            endif

		    INSN_182BE2B27:
		    local55[1] = local55

		    if (local55 == 0)
                goto INSN_182BE2B76
            endif

		    if (local55 == 0)
                goto INSN_182BE33FA
            endif

		    INSN_182BE2B76:
		    local55[2] = local55
		    System.Int32 startCastCounter4 = isCastingState.StartCastCounter

		    if (startCastCounter4 == 0)
                goto INSN_182BE2BC6
            endif

		    if (startCastCounter4 == 0)
                goto INSN_182BE341A
            endif

		    INSN_182BE2BC6:
		    local55[3] = startCastCounter4

		    if (startCastCounter4 == 0)
                goto INSN_182BE2C13
            endif

		    if (startCastCounter4 == 0)
                goto INSN_182BE343A
            endif

		    INSN_182BE2C13:
		    local55[4] = startCastCounter4
		    Unity.Entities.Entity ability4 = isCastingState.Ability

		    if (ability4 == 0)
                goto INSN_182BE2C63
            endif

		    if (ability4 == 0)
                goto INSN_182BE345A
            endif

		    INSN_182BE2C63:
		    local55[5] = ability4

		    INSN_182BE2C88:
		    local55[0] = ability4

		    if (ability4 == 0)
                goto INSN_182BE2CD5
            endif

		    if (ability4 == 0)
                goto INSN_182BE3490
            endif

		    INSN_182BE2CD5:
		    local55[1] = ability4

		    if (ability4 == 0)
                goto INSN_182BE2D24
            endif

		    if (ability4 == 0)
                goto INSN_182BE34B0
            endif

		    INSN_182BE2D24:
		    local55[2] = ability4
		    System.Int32 startCastCounter5 = isCastingState.StartCastCounter

		    if (startCastCounter5 == 0)
                goto INSN_182BE2D74
            endif

		    if (startCastCounter5 == 0)
                goto INSN_182BE34D0
            endif

		    INSN_182BE2D74:
		    local55[3] = startCastCounter5

		    if (startCastCounter5 == 0)
                goto INSN_182BE2DC1
            endif

		    if (startCastCounter5 == 0)
                goto INSN_182BE34F0
            endif

		    INSN_182BE2DC1:
		    local55[4] = startCastCounter5
		    Unity.Entities.Entity ability5 = isCastingState.Ability

		    if (ability5 == 0)
                goto INSN_182BE2E11
            endif

		    if (ability5 == 0)
                goto INSN_182BE3510
            endif

		    INSN_182BE2E11:
		    local55[5] = ability5

		    System.String string3 = System.String.Format("Server PostCastFinished. Frame: {0} ThisFrameState: {1} LastFrameState: {2} StartCastCounter: {3} isPreCasting: {4} isCastingState.Ability: {5}", local55) //(String format, Object[] args)
		    ulong local62 = 0

		    UnityEngine.Debug.Log(string3) //(Object message)

		    INSN_182BE2E67:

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
                goto INSN_182BE2FA4
            endif

		    if (constant293 == 0)
                goto INSN_182BE3536
            endif

		    INSN_182BE2FA4:

		    if (constant293 == 0)
                goto INSN_182BE2FF1
            endif

		    if (constant293 == 0)
                goto INSN_182BE3556
            endif

		    INSN_182BE2FF1:

		    if (constant293 == 0)
                goto INSN_182BE3040
            endif

		    if (constant293 == 0)
                goto INSN_182BE3576
            endif

		    INSN_182BE3040:
		    System.Int32 startCastCounter6 = isCastingState.StartCastCounter

		    if (startCastCounter6 == 0)
                goto INSN_182BE3090
            endif

		    if (startCastCounter6 == 0)
                goto INSN_182BE3596
            endif

		    INSN_182BE3090:
		    startCastCounter6.m_value = startCastCounter6

		    if (startCastCounter6 == 0)
                goto INSN_182BE30DD
            endif

		    if (startCastCounter6 == 0)
                goto INSN_182BE35B6
            endif

		    INSN_182BE30DD:
		    startCastCounter6.m_value = startCastCounter6
		    Unity.Entities.Entity ability6 = isCastingState.Ability

		    if (ability6 == 0)
                goto INSN_182BE312D
            endif

		    if (ability6 == 0)
                goto INSN_182BE35D6
            endif

		    INSN_182BE312D:
		    ability6.Index = ability6
		    throw new System.NullReferenceException()

		    INSN_182BE3158:

		    INSN_182BE3178:

		    INSN_182BE3198:

		    INSN_182BE31B8:

		    INSN_182BE31D8:

		    INSN_182BE31F8:

		    INSN_182BE3218:

		    INSN_182BE322E:

		    INSN_182BE324E:

		    INSN_182BE326E:

		    INSN_182BE328E:

		    INSN_182BE32AE:

		    INSN_182BE32CE:

		    INSN_182BE3304:

		    INSN_182BE3324:

		    INSN_182BE3344:

		    INSN_182BE3364:

		    INSN_182BE3384:

		    INSN_182BE33A4:

		    INSN_182BE33BA:

		    INSN_182BE33DA:

		    INSN_182BE33FA:

		    INSN_182BE341A:

		    INSN_182BE343A:

		    INSN_182BE345A:

		    INSN_182BE3490:

		    INSN_182BE34B0:

		    INSN_182BE34D0:

		    INSN_182BE34F0:

		    INSN_182BE3510:

		    INSN_182BE3536:

		    INSN_182BE3556:

		    INSN_182BE3576:

		    INSN_182BE3596:

		    INSN_182BE35B6:

		    INSN_182BE35D6:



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
            goto INSN_182BE13FD
        endif

		.DestroyEntity()

		INSN_182BE13FD:

		System.Boolean isEmptyIgnoreFilter3 = removeAbilityPostCastFinishedEventQuery.IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter3 != False)
            goto INSN_182BE1425
        endif

		.DestroyEntity()

		INSN_182BE1425:

		System.Boolean isEmptyIgnoreFilter4 = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter4 != False)
            goto INSN_182BE1452
        endif

		.DestroyEntity()

		INSN_182BE1452:

		System.Boolean isEmptyIgnoreFilter5 = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter5 != False)
            goto INSN_182BE147F
        endif

		.DestroyEntity()

		INSN_182BE147F:

		System.Boolean isEmptyIgnoreFilter6 = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter6 != False)
            goto INSN_182BE14AC
        endif

		.DestroyEntity()

		INSN_182BE14AC:
		return


