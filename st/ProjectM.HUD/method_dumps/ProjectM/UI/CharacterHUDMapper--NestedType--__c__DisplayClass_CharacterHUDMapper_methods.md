Type: <>c__DisplayClass_CharacterHUDMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper
	System.Void OriginalLambdaBody(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance& cacheInstance, ProjectM.UI.CharacterHUDEntry/Data& data)
		ulong local4 = 0
		ulong local5 = 0
		System.Boolean local6 = cacheInstance.Free == local4

		StunShared.UI.UIHelper.SetActive<ProjectM.UI.CharacterHUDEntry>(element, local6) //(T behaviour, Boolean isActive)

		if (cacheInstance.Free == False)
		    ProjectM.UI.CharacterHUDSettings characterHUDSettings = element.CharacterHUDSettings
		    ulong local10 = 0

		    ProjectM.UI.CharacterHUDSettings/TeamHUDSetting teamHUDSetting = element.GetTeamHUDSetting()
		    System.Single single = teamHUDSetting.DamageColor.a

		    System.Boolean boolean = ProjectM.UI.CharacterHUDMapper.UpdateBloodQuality()
		    ProjectM.UI.CharacterHUDMapper <>4__this = this.<>4__this

		    System.Boolean boolean2 = <>4__this.UpdateProgressBar(element, data) //(CharacterHUDEntry element, Data& data)
		    ProjectM.UI.CharacterHUDMapper <>4__this2 = this.<>4__this
		    ulong local22 = 0

		    System.Boolean boolean3 = <>4__this2.UpdateCastTime(element, data) //(CharacterHUDEntry element, Data& data)
		    ProjectM.UI.CharacterHUDMapper <>4__this3 = this.<>4__this

		    System.Boolean boolean4 = <>4__this3.UpdateLevelDifference()
		    ProjectM.UI.CharacterHUDMapper <>4__this4 = this.<>4__this

		    System.Boolean boolean5 = <>4__this4.UpdateName(element, data, local22, local5) //(CharacterHUDEntry element, Data& data, TeamHUDSetting& teamSettings, Single levelDiff)

		    if (boolean5 == False)
		    else
		        System.Boolean local29 = boolean2 == False
		    endif
            

		    System.Boolean boolean6 = ProjectM.UI.CharacterHUDMapper.UpdateAbilityCharge(element, data) //(CharacterHUDEntry element, Data& data)
		    ProjectM.UI.CharacterHUDMapper <>4__this5 = this.<>4__this
		    boolean2 = boolean6
		    ulong local33 = 0

		    System.Boolean boolean7 = <>4__this5.UpdateAbilityCharge2(element, data) //(CharacterHUDEntry element, Data& data)
		    ProjectM.UI.CharacterHUDMapper <>4__this6 = this.<>4__this
		    local29 = boolean7

		    System.Boolean boolean8 = <>4__this6.UpdateHealth(element, data, local33, local5) //(CharacterHUDEntry element, Data& data, TeamHUDSetting& teamSettings, Single levelDiff)
		    ProjectM.UI.CharacterHUDMapper <>4__this7 = this.<>4__this

		    System.Boolean boolean9 = <>4__this7.UpdateEnergy(element, data) //(CharacterHUDEntry element, Data& data)
		    UnityEngine.UI.Image servantInventoryIcon = element.ServantInventoryIcon
		    ulong local42 = 0

		    System.Boolean boolean10 = UnityEngine.Object.op_Inequality(servantInventoryIcon, local42) //(Object x, Object y)

		    if (boolean10 == False)
                goto INSN_180594966
            endif
		    UnityEngine.UI.Image servantInventoryIcon2 = element.ServantInventoryIcon

		    StunShared.UI.UIHelper.SetActive()

		    INSN_180594966:
		    UnityEngine.UI.Image voiceIcon = element.VoiceIcon
		    ulong local49 = 0

		    System.Boolean boolean11 = UnityEngine.Object.op_Inequality(voiceIcon, local49) //(Object x, Object y)

		    if (boolean11 == False)
                goto INSN_180594A13
            endif
		    UnityEngine.UI.Image voiceMutedIcon = element.VoiceMutedIcon
		    ulong local53 = 0

		    System.Boolean boolean12 = UnityEngine.Object.op_Inequality(voiceMutedIcon, local53) //(Object x, Object y)

		    if (boolean12 == False)
                goto INSN_180594A13
            endif
		    UnityEngine.UI.Image voiceIcon2 = element.VoiceIcon

		    if (data.PrefabType != constant42)
                goto INSN_1805949FB
            endif

		    if (data.IsSpeaking == local10)
                goto INSN_1805949FB
            endif

		    if (this.voiceConnected != local10)
                goto INSN_1805949F7
            endif
		    ulong local57 = 0

		    StunShared.UI.UIHelper.SetActive(voiceIcon2, local57) //(MonoBehaviour behaviour, Boolean isActive)

		    INSN_1805949F7:

		    INSN_1805949FB:
		    ulong local59 = 0

		    StunShared.UI.UIHelper.SetActive(voiceIcon2, local59) //(MonoBehaviour behaviour, Boolean isActive)
		    ulong local60 = 0
		    UnityEngine.UI.Image voiceMutedIcon2 = element.VoiceMutedIcon

		    StunShared.UI.UIHelper.SetActive(voiceMutedIcon2, local60) //(MonoBehaviour behaviour, Boolean isActive)

		    INSN_180594A13:
		    ProjectM.UI.CharacterHUDMapper <>4__this8 = this.<>4__this

		    System.Boolean boolean13 = <>4__this8.UpdateWeaponCharges(element, data) //(CharacterHUDEntry element, Data& data)
		    ProjectM.UI.CharacterHUDMapper <>4__this9 = this.<>4__this

		    System.Boolean boolean14 = <>4__this9.UpdateJumpDown(element, data) //(CharacterHUDEntry element, Data& data)
		    UnityEngine.UI.Image pvPProtection = element.PvPProtection
		    ulong local71 = 0

		    System.Boolean boolean15 = UnityEngine.Object.op_Inequality(pvPProtection, local71) //(Object x, Object y)

		    if (boolean15 == False)
                goto INSN_180594AB9
            endif
		    UnityEngine.UI.Image pvPProtection2 = element.PvPProtection

		    UnityEngine.GameObject gameObject = pvPProtection2.gameObject
		    System.Boolean isPvPProtected = data.IsPvPProtected

		    StunShared.UI.UIHelper.SetActive(gameObject, isPvPProtected) //(GameObject gameObject, Boolean isActive)

		    INSN_180594AB9:
		    System.Single single2 = element.Position.z

		    if (pvPProtection2 != 0)
                goto INSN_180594AFC
            endif

		    if (pvPProtection2 != 0)
                goto INSN_180594AFC
            endif

		    if (pvPProtection2 == 0)
                goto INSN_180594B92
            endif

		    INSN_180594AFC:

		    UnityEngine.RectTransform rect = element.Rect
		    ProjectM.UI.CharacterHUDMapper <>4__this10 = this.<>4__this
		    Unity.Mathematics.float3 position = data.Position
		    UnityEngine.Canvas _HudCanvas = <>4__this10._HudCanvas

		    System.Single scaleFactor = _HudCanvas.scaleFactor
		    ProjectM.UI.CharacterHUDMapper <>4__this11 = this.<>4__this
		    System.Single single3 = data.Position.y
		    UnityEngine.Canvas _HudCanvas2 = <>4__this11._HudCanvas

		    System.Single scaleFactor2 = _HudCanvas2.scaleFactor

		    rect.set_anchoredPosition()

		    INSN_180594B92:

		    UnityEngine.RectTransform rect2 = element.Rect

		    UnityEngine.Quaternion rotation = .rotation
		    Unity.Mathematics.quaternion rotation2 = data.Rotation

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (rotation != 0)
                goto INSN_180594C7F
            endif

		    UnityEngine.RectTransform rect3 = element.Rect
		    Unity.Mathematics.quaternion rotation3 = data.Rotation

		    [instruction error - managed method being called is null]

		    rect3.set_rotation()

		    INSN_180594C7F:

		    UnityEngine.RectTransform rect4 = element.Rect
		    ProjectM.UI.CharacterHUDSettings characterHUDSettings2 = element.CharacterHUDSettings
		    System.Single screenPosNormalized = data.ScreenPosNormalized
		    single = screenPosNormalized
		    System.Single local114 = screenPosNormalized * characterHUDSettings2.MaxXRotation
		    System.Single local115 = single * characterHUDSettings2.MaxYRotation
		    System.Single local116 = screenPosNormalized * characterHUDSettings2.MaxZRotation

		    rect4.Rotate()
		    StunShared.UI.Motion2DInOut healthMotion = element.HealthMotion
		    System.Single single4 = data.Position.z
		    element.Position.z = single4

		    if (healthMotion == 0)
                goto INSN_180594D5D
            endif

		    if ( == local10)
                goto INSN_180594D31
            endif
		    System.Boolean used = cacheInstance.Used

		    INSN_180594D31:
		    System.Boolean local121 = used != False

		    StunShared.UI.Evaluateable/State state = healthMotion.Evaluate(local121) //(Boolean show)
		    System.Int32 local124 = state.value__

		    ..ctor(local124) //(T value)

		    INSN_180594D5D:
		    StunShared.UI.Motion2DInOut energyMotion = element.EnergyMotion

		    if (energyMotion == 0)
                goto INSN_180594D87
            endif

		    if ( == local10)
                goto INSN_180594D7A
            endif
		    System.Boolean used2 = cacheInstance.Used

		    INSN_180594D7A:
		    System.Boolean local127 = used2 != False

		    StunShared.UI.Evaluateable/State state2 = energyMotion.Evaluate(local127) //(Boolean show)

		    INSN_180594D87:
		    StunShared.UI.Motion2DInOut nameMotion = element.NameMotion

		    if (nameMotion == 0)
                goto INSN_180594DCB
            endif

		    if (local10 == 0)
                goto INSN_180594D9F
            endif
		    System.Boolean used3 = cacheInstance.Used

		    INSN_180594D9F:
		    System.Boolean local132 = used3 != False

		    StunShared.UI.Evaluateable/State state3 = nameMotion.Evaluate(local132) //(Boolean show)
		    System.Int32 local135 = state3.value__

		    ..ctor(local135) //(T value)

		    INSN_180594DCB:
		    StunShared.UI.Motion2DInOut progressBarMotion = element.ProgressBarMotion

		    if (progressBarMotion == 0)
                goto INSN_180594E1C
            endif
		    System.Boolean used4 = cacheInstance.Used
		    System.Boolean local138 = used4 != False

		    StunShared.UI.Evaluateable/State state4 = progressBarMotion.Evaluate(local138) //(Boolean show)
		    System.Int32 local141 = state4.value__

		    progressBarMotion..ctor(local141) //(T value)

		    INSN_180594E1C:
		    StunShared.UI.Motion2DInOut castTimeMotion = element.CastTimeMotion

		    if (castTimeMotion == 0)
                goto INSN_180594E6B
            endif

		    if ( == local10)
                goto INSN_180594E39
            endif
		    System.Boolean used5 = cacheInstance.Used

		    INSN_180594E39:
		    System.Boolean local144 = used5 != False

		    StunShared.UI.Evaluateable/State state5 = castTimeMotion.Evaluate(local144) //(Boolean show)
		    System.Int32 local147 = state5.value__

		    castTimeMotion..ctor(local147) //(T value)

		    INSN_180594E6B:
		    StunShared.UI.Motion2DInOut levelDiffMotion = element.LevelDiffMotion

		    if (levelDiffMotion == 0)
                goto INSN_180594EC3
            endif

		    if ( != local10)
                goto INSN_180594E86
            endif

		    INSN_180594E86:
		      = local10.
		    System.Boolean local149 = local10 != 0

		    StunShared.UI.Evaluateable/State state6 = levelDiffMotion.Evaluate(local149) //(Boolean show)
		    System.Int32 local152 = state6.value__

		    levelDiffMotion..ctor(local152) //(T value)

		    INSN_180594EC3:
		    System.Boolean local153 = local10 == 1

		    if (local153 != local10)
                goto INSN_180594F30
            endif
		    System.Boolean local154 = local10 == 1

		    if (local154 != local10)
                goto INSN_180594F30
            endif
		    System.Boolean local155 = local10 == 1

		    if (local155 != local10)
                goto INSN_180594F30
            endif
		    System.Boolean local156 = local10 == 1

		    if (local156 != local10)
                goto INSN_180594F30
            endif
		    System.Boolean local157 = local10 == 1

		    if (local157 != local10)
                goto INSN_180594F30
            endif
		    . = 1

		    INSN_180594F30:
		      = local10.

		    local10.UpdateZoom(element, data) //(CharacterHUDEntry element, Data& data)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper
	System.Void ReadFromDisplayClass(ProjectM.UI.CharacterHUDMapper/<>c__DisplayClass8_0& displayClass)
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		this.<>4__this = constant1
		System.Boolean voiceConnected = displayClass.voiceConnected
		this.voiceConnected = voiceConnected
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper
	System.Void WriteToDisplayClass(ProjectM.UI.CharacterHUDMapper/<>c__DisplayClass8_0& displayClass)
		displayClass.gameDataSystem = constant1
		ProjectM.UI.CharacterHUDMapper <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		System.Boolean voiceConnected = this.voiceConnected
		displayClass.voiceConnected = voiceConnected
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance> runtime_cacheInstance = runtimes.runtime_cacheInstance
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.UI.CharacterHUDEntry characterHUDEntry = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance hUDCacheInstance = .For(local5) //(Int32 i)

		    ProjectM.UI.CharacterHUDEntry/Data data = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(characterHUDEntry, hUDCacheInstance, data) //(CharacterHUDEntry element, HUDCacheInstance& cacheInstance, Data& data)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper
	System.Void ScheduleTimeInitialize(ProjectM.UI.CharacterHUDMapper componentSystem, ProjectM.UI.CharacterHUDMapper/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CharacterHUDMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper <>c__DisplayClass_CharacterHUDMapper = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper>()
		return


