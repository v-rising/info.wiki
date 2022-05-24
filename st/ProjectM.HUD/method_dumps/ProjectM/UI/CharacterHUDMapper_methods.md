Type: CharacterHUDMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.GameDataSystem existingSystem = world.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 88 = 88
		ulong local4 = 0
		UnityEngine.Canvas _HudCanvas = this._HudCanvas
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_HudCanvas, local8) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		    System.Boolean local11 = "{il2cpp field on {'constant23' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StaticFieldsPtr)}, offset 0x14}" == 4

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    System.Int32 88 = 88

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>CharacterHUDMapper_entityQuery = this.<>CharacterHUDMapper_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>CharacterHUDMapper_profilerMarker = this.<>CharacterHUDMapper_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant36 != 0)
                goto INSN_180EE5C50
            endif

		    .WriteToDisplayClass()
		else

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		    ulong local25 = 0

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(local25, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local25) //(IntPtr markerPtr)

		    if (constant48 != 0)
                goto INSN_180EE5C5B
            endif

		    [instruction error - managed method being called is null]
		endif
        
		return

		INSN_180EE5C50:

		INSN_180EE5C5B:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Void UpdateZoom(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDEntry/Data& data)
		ProjectM.UI.CharacterHUDSettings characterHUDSettings = element.CharacterHUDSettings
		System.Single normalizedZoom = data.NormalizedZoom

		System.Single single = .Evaluate(normalizedZoom) //(Single normalizedZoom)

		System.Single single2 = UnityEngine.Mathf.Clamp01(single) //(Single value)
		UnityEngine.CanvasGroup rootCanvasGroup = element.RootCanvasGroup

		System.Single alpha = rootCanvasGroup.alpha

		if (rootCanvasGroup != 0)
		    UnityEngine.CanvasGroup rootCanvasGroup2 = element.RootCanvasGroup
		    normalizedZoom = single2

		    rootCanvasGroup2.alpha = normalizedZoom
		endif
        
		ProjectM.UI.CharacterHUDSettings characterHUDSettings2 = element.CharacterHUDSettings
		System.Single normalizedZoom2 = data.NormalizedZoom

		System.Single single3 = .Evaluate(normalizedZoom2) //(Single normalizedZoom)
		UnityEngine.CanvasGroup rootCanvasGroup3 = element.RootCanvasGroup

		UnityEngine.Transform transform = rootCanvasGroup3.transform

		UnityEngine.Vector3 localScale = .localScale
		System.Single single4 = localScale.z

		System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		if (boolean == False)
            goto INSN_180EE814D
        endif
		UnityEngine.CanvasGroup rootCanvasGroup4 = element.RootCanvasGroup

		UnityEngine.Transform transform2 = rootCanvasGroup4.transform

		transform2.set_localScale()

		INSN_180EE814D:
		ProjectM.UI.CharacterHUDSettings characterHUDSettings3 = element.CharacterHUDSettings
		System.Single normalizedZoom3 = data.NormalizedZoom

		System.Single single5 = .Evaluate(normalizedZoom3) //(Single normalizedZoom)

		if (characterHUDSettings3 == 0)
            goto INSN_180EE8184
        endif
		element.<OffsetY>k__BackingField = single5

		INSN_180EE8184:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	static System.Boolean UpdateBloodQuality(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDEntry/Data& data, ProjectM.GameDataSystem gameDataSystem)
		ulong local3 = 0
		ulong local4 = 0
		UnityEngine.UI.Image bloodIcon = element.BloodIcon
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(bloodIcon, local7) //(Object x, Object y)

		if (boolean == False)

		    if ( != local3)

		        [instruction error - managed method being called is null]

		        if (boolean == False)

		            System.Single value = .Value

		            System.Single value2 = .Value
		            System.Single local13 = value2 / 100
		            System.Single local14 =  * 0.75

		            ..ctor(1, local14, local14) //(Single r, Single g, Single b)
		            LocalizedText bloodQualityText = element.BloodQualityText

		            System.String string = .ToString()

		            System.String string2 = System.String.Concat(string, "%") //(String str0, String str1)

		            StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create(string, "value") //(String key, String value)

		            bloodQualityText.SetKeyValue()
		            LocalizedText bloodQualityText2 = element.BloodQualityText

		            bloodQualityText2.SetColor()
		            ulong local28 = 0

		            ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem.ManagedDataRegistry

		            System.Boolean boolean2 = .TryGet<ProjectM.UI.ManagedUnitBloodTypeData>(local28, local3) //(PrefabGUID prefabGUID, T& component)

		            if (boolean2 != False)
		                UnityEngine.UI.Image bloodIcon2 = element.BloodIcon
		                  = local3.

		                bloodIcon2.sprite = local3
		            endif
                    
		              = local3.

		            System.Boolean boolean3 = ProjectM.AssetGuid.op_Equality()

		            if (boolean3 == False)
                        goto INSN_180EE698A
                    endif
		            LocalizedText bloodQualityText3 = element.BloodQualityText
		              = local3.

		            System.String string3 = StunLocalization.Localization.Get()

		            StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()

		            bloodQualityText3.SetKeyValue()

		            INSN_180EE698A:
		            return True
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Boolean UpdateProgressBar(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDEntry/Data& data)
		ulong local3 = 0
		UnityEngine.GameObject progressBarParent = element.ProgressBarParent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(progressBarParent, local6) //(Object x, Object y)

		if (boolean == False)

		    if ( == boolean)
		    else

		        System.Int32 value = .Value
		        System.Boolean local11 = value != -1
		    endif
            
		    UnityEngine.GameObject progressBarParent2 = element.ProgressBarParent

		    StunShared.UI.UIHelper.SetActive(progressBarParent2, local11) //(GameObject gameObject, Boolean isActive)

		    if (local11 == False)
                goto INSN_180EE7DDE
            endif

		    Unity.Entities.World world = base.World

		    ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap

		    System.Int32 value2 = .Value

		    Unity.Entities.Entity item = .Item

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.UI.UseCharacterHudProgressBarManaged componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.UI.UseCharacterHudProgressBarManaged>(entityManager, item) //(EntityManager manager, Entity entity)
		    UnityEngine.UI.Image progressBar = element.ProgressBar
		    System.Single progressBarPercentage = data.ProgressBarPercentage

		    if (componentData.Reverse == False)
                goto INSN_180EE7D3F
            endif

		    INSN_180EE7D3F:

		    progressBar.fillAmount = progressBarPercentage
		    UnityEngine.Color color = componentData.Color
		    UnityEngine.UI.Image progressBar2 = element.ProgressBar

		    UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit(color) //(Color c)
		    System.Int32 local31 = color32.rgba

		    StunShared.UI.UIHelper.SetColor()
		    UnityEngine.Color color2 = componentData.Color
		    UnityEngine.UI.Image progressBarGlow = element.ProgressBarGlow

		    UnityEngine.Color32 color322 = UnityEngine.Color32.op_Implicit(color2) //(Color c)
		    System.Int32 local37 = color322.rgba

		    StunShared.UI.UIHelper.SetColor()
		    LocalizedText progressBarText = element.ProgressBarText
		    StunLocalization.LocalizationKey name = componentData.Name

		    progressBarText.Set(name) //(LocalizationKey localizationKey)
		    return True
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Boolean UpdateWeaponCharges(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDEntry/Data& data)
		ProjectM.UI.WeaponCharges weaponCharges = element.WeaponCharges

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		      = data.
		    ProjectM.UI.WeaponCharges weaponCharges2 = element.WeaponCharges

		    StunShared.UI.UIHelper.SetActive()

		    if ( != 0)
		        UnityEngine.UI.Image weaponChange_1 = element.WeaponCharges.WeaponChange_1

		        System.Int32 value = .Value
		        ProjectM.UI.CharacterHUDSettings characterHUDSettings = element.CharacterHUDSettings
		        ProjectM.UI.CharacterHUDSettings/WeaponChargesColors weaponChargesColorsData = characterHUDSettings.WeaponChargesColorsData

		        UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		        System.Int32 local17 = color32.rgba

		        StunShared.UI.UIHelper.SetColor()
		        UnityEngine.UI.Image weaponChange_2 = element.WeaponCharges.WeaponChange_2

		        System.Int32 value2 = .Value
		        ProjectM.UI.CharacterHUDSettings characterHUDSettings2 = element.CharacterHUDSettings
		        ProjectM.UI.CharacterHUDSettings/WeaponChargesColors weaponChargesColorsData2 = characterHUDSettings2.WeaponChargesColorsData

		        UnityEngine.Color32 color322 = UnityEngine.Color32.op_Implicit()
		        System.Int32 local26 = color322.rgba

		        StunShared.UI.UIHelper.SetColor()
		        UnityEngine.UI.Image weaponChange_3 = element.WeaponCharges.WeaponChange_3

		        System.Int32 value3 = .Value
		        ProjectM.UI.CharacterHUDSettings characterHUDSettings3 = element.CharacterHUDSettings

		        if (value3 == 1)
		        else
		            UnityEngine.Color bigWeaponCharge_Inactive = characterHUDSettings3.WeaponChargesColorsData.BigWeaponCharge_Inactive
		        endif
                

		        UnityEngine.Color32 color323 = UnityEngine.Color32.op_Implicit(bigWeaponCharge_Inactive) //(Color c)
		        System.Int32 local35 = color323.rgba

		        StunShared.UI.UIHelper.SetColor()
		        System.Int64 local36 = 1
		        return local36
		    endif
            
		    ulong local37 = 0
		    return local37
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Boolean UpdateJumpDown(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDEntry/Data& data)
		LocalizedText jumpDownText = element.JumpDownText
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(jumpDownText, local7) //(Object x, Object y)

		if (boolean == False)
		    System.Single jumpAnimationTime = element.JumpAnimationTime

		    Unity.Core.TimeData time = base.Time
		    System.Single deltaTime = time.DeltaTime

		    if ( == 0)
		        StunShared.UI.Motion2DInOut jumpDownFade = element.JumpDownFade
		        System.Collections.Generic.List`1<StunShared.UI.Motion2DBinding> inMotions = jumpDownFade.InMotions

		        if ( <= 0)
		            ulong local15 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        endif
                
		        T[] _items = inMotions._items
		        T local17 = _items[0]
		          = .
		        ulong local19 = 0

		        System.Single single = UnityEngine.Mathf.Clamp(deltaTime, local19, local6) //(Single value, Single min, Single max)
		        StunShared.UI.Motion2DInOut jumpDownFade2 = element.JumpDownFade
		        deltaTime = single
		        System.Int32 1 = 1

		        jumpDownFade2.Evaluate(1, single) //(Direction direction, Single t)
		    else

		        System.Boolean value = .Value

		        if (value == False)
		        endif
                
		        StunShared.UI.Motion2DInOut jumpDownFade3 = element.JumpDownFade
		        System.Collections.Generic.List`1<StunShared.UI.Motion2DBinding> inMotions2 = jumpDownFade3.InMotions

		        if ( > 0)
                    goto INSN_180EE70F7
                endif
		        ulong local26 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_180EE70F7:
		        T[] _items2 = inMotions2._items
		        T local28 = _items2[0]
		          = .
		        ulong local30 = 0

		        System.Single single2 = UnityEngine.Mathf.Clamp(jumpAnimationTime, local30, local6) //(Single value, Single min, Single max)
		        StunShared.UI.Motion2DInOut jumpDownFade4 = element.JumpDownFade
		        deltaTime = single2
		        System.Int32 1 = 1

		        jumpDownFade4.Evaluate(1, single2) //(Direction direction, Single t)
		        ulong local34 = 0

		        ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		        inputSystem.GetKeyInputMap()
		        LocalizedText jumpDownText2 = element.JumpDownText

		        StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		        System.String format = localizedKeyValue.IntValue.Format
		        System.String format2 = localizedKeyValue.FloatValue.Format
		        System.Type _ValueType = localizedKeyValue._ValueType

		        jumpDownText2.SetKeyValue()
		    endif
            
		    element.JumpAnimationTime = deltaTime

		    if ( == 0)
                goto INSN_180EE7228
            endif

		    System.Boolean value2 = .Value
		    return value2
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Boolean UpdateLevelDifference(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDEntry/Data& data, ProjectM.UI.CharacterHUDSettings/TeamHUDSetting& teamSettings, System.Single& levelDiff)
		ulong local5 = 0

		if ( != local5)

		    if ( != local5)

		        System.Single value = .Value

		        System.Single value2 = .Value
		    endif
            
		    LocalizedText levelText = element.LevelText
		    ulong local10 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(levelText, local10) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_180EE77DF
            endif

		    if ( == local5)
                goto INSN_180EE735F
            endif
		      = data.

		    INSN_180EE735F:
		    System.Boolean local12 = local5 != 0
		    UnityEngine.UI.Image skullIcon = element.SkullIcon
		    ulong local16 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(skullIcon, local16) //(Object x, Object y)
		    LocalizedText levelText2 = element.LevelText

		    StunShared.UI.UIHelper.SetActive<LocalizedText>(levelText2, boolean2) //(T behaviour, Boolean isActive)
		    UnityEngine.UI.Image levelBackground = element.LevelBackground

		    StunShared.UI.UIHelper.SetActive()
		    UnityEngine.UI.Image skullIcon2 = element.SkullIcon
		    ulong local23 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(skullIcon2, local23) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_180EE7452
            endif
		    UnityEngine.UI.Image skullIcon3 = element.SkullIcon

		    StunShared.UI.UIHelper.SetActive()

		    INSN_180EE7452:

		    if (local5 == 0)
                goto INSN_180EE77B8
            endif
		    LocalizedText levelText3 = element.LevelText

		    System.Single value3 = .Value
		    System.Collections.Generic.Dictionary`2<System.Int32,System.String> _CachedStringStandardN0 = CachedStrings._CachedStringStandardN0
		    System.Func`2<System.Int32,System.String> <>9__14_0 = CachedStrings/<>c.<>9__14_0

		    if (<>9__14_0 != 0)
                goto INSN_180EE75ED
            endif
		    CachedStrings/<>c <>c = CachedStrings/<>c.<>9
		    System.Func`2<System.Int32,System.String> func = new System.Func`2<System.Int32,System.String>()

		    func..ctor(<>c, {'<StandardN0>b__14_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 40
		    CachedStrings/<>c.<>9 = func

		    INSN_180EE75ED:
		    System.Int64 local34 = 1

		    System.String orCache = CachedStrings.GetOrCache<System.Int32>(boolean2, local34, _CachedStringStandardN0, func) //(T value, Boolean cacheIfMissing, Dictionary`2 cache, Func`2 toString)

		    levelText3.ForceSet(orCache) //(String text)

		    if (data.TeamType == 3)
                goto INSN_180EE7662
            endif
		    LocalizedText levelText4 = element.LevelText

		    INSN_180EE7662:
		    ProjectM.UI.CharacterHUDSettings characterHUDSettings = element.CharacterHUDSettings

		    if ( >= value3)
                goto INSN_180EE7718
            endif

		    if ( >= value3)
                goto INSN_180EE76FC
            endif

		    if ( >= value3)
                goto INSN_180EE76E0
            endif

		    if ( >= value3)
                goto INSN_180EE76C4
            endif
		    LocalizedText levelText5 = element.LevelText

		    INSN_180EE76C4:
		    LocalizedText levelText6 = element.LevelText

		    INSN_180EE76E0:
		    LocalizedText levelText7 = element.LevelText

		    INSN_180EE76FC:
		    LocalizedText levelText8 = element.LevelText

		    INSN_180EE7718:
		    LocalizedText levelText9 = element.LevelText
		    ProjectM.UI.CharacterHUDSettings/LevelDifferenceColors levelDifferenceColorsData = characterHUDSettings.LevelDifferenceColorsData

		    levelText9.SetColor()
		    UnityEngine.UI.Image levelImage = element.LevelImage
		    ulong local52 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(levelImage, local52) //(Object x, Object y)

		    if (boolean4 == False)
                goto INSN_180EE77B8
            endif
		    LocalizedText levelText10 = element.LevelText
		    UnityEngine.UI.Image levelImage2 = element.LevelImage

		    UnityEngine.Color color = .GetColor()

		    UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		    System.Int32 local62 = color32.rgba

		    StunShared.UI.UIHelper.SetColor()

		    INSN_180EE77B8:
		    return constant111

		    INSN_180EE77DF:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Boolean UpdateCastTime(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDEntry/Data& data)
		ProjectM.HUDShowFlag castTimeHUDShowFlag = element.CastTimeHUDShowFlag

		System.Boolean boolean = ProjectM.UI.HUDShowFlagExtensions.ShouldShowHUD(castTimeHUDShowFlag, data) //(HUDShowFlag showFlag, Data& data)

		if (boolean != False)

		    if ( != 0)
		        UnityEngine.RectTransform castBar = element.CastBar
		        ulong local8 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(castBar, local8) //(Object x, Object y)

		        if (boolean2 == False)
		            UnityEngine.UI.Image castBarFill = element.CastBarFill

		            System.Single value = .Value

		            StunShared.UI.UIHelper.SetFillAmount(castBarFill, value) //(Image image, Single fillAmount)
		            return True
		        endif
                
		        ulong local13 = 0
		        return local13
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Boolean UpdateHealth(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDEntry/Data& data, ProjectM.UI.CharacterHUDSettings/TeamHUDSetting& teamSettings, System.Single levelDiff)
		ProjectM.HUDShowFlag healthHUDShowFlag = element.HealthHUDShowFlag

		System.Boolean boolean = ProjectM.UI.HUDShowFlagExtensions.ShouldShowHUD(healthHUDShowFlag, data) //(HUDShowFlag showFlag, Data& data)
		UnityEngine.UI.Image image = element.Image
		ulong local10 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(image, local10) //(Object x, Object y)

		if (boolean2 == False)
		    System.Single healthFill = data.HealthFill
		    UnityEngine.UI.Image image2 = element.Image

		    StunShared.UI.UIHelper.SetFillAmount(image2, healthFill) //(Image image, Single fillAmount)
		    System.Single absorbFill = data.AbsorbFill
		    UnityEngine.UI.Image absorbImage = element.AbsorbImage

		    StunShared.UI.UIHelper.SetFillAmount(absorbImage, absorbFill) //(Image image, Single fillAmount)
		    System.Single recentDamageTakenFill = data.RecentDamageTakenFill
		    UnityEngine.UI.Image recentDamageTakenImage = element.RecentDamageTakenImage

		    StunShared.UI.UIHelper.SetFillAmount(recentDamageTakenImage, recentDamageTakenFill) //(Image image, Single fillAmount)
		    UnityEngine.UI.Image recoveryImage = element.RecoveryImage
		    ulong local23 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(recoveryImage, local23) //(Object x, Object y)

		    if (boolean3 != False)
		        System.Single recoveryFill = data.RecoveryFill
		        UnityEngine.UI.Image recoveryImage2 = element.RecoveryImage

		        StunShared.UI.UIHelper.SetFillAmount(recoveryImage2, recoveryFill) //(Image image, Single fillAmount)
		    endif
            
		    UnityEngine.Color frameColor = teamSettings.FrameColor
		    UnityEngine.UI.Image frameImage = element.FrameImage

		    UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit(frameColor) //(Color c)
		    System.Int32 local33 = color32.rgba

		    StunShared.UI.UIHelper.SetColor()
		    UnityEngine.Color damageColor = teamSettings.DamageColor
		    UnityEngine.UI.Image recentDamageTakenImage2 = element.RecentDamageTakenImage

		    UnityEngine.Color32 color322 = UnityEngine.Color32.op_Implicit(damageColor) //(Color c)
		    System.Int32 local39 = color322.rgba

		    StunShared.UI.UIHelper.SetColor()
		    UnityEngine.UI.Image image3 = element.Image

		    if (data.IsVampireHunter != False)
                goto INSN_180EE6ED5
            endif

		    if (constant20 == 3)
                goto INSN_180EE6E6B
            endif
		    UnityEngine.Color healthColor = teamSettings.HealthColor

		    INSN_180EE6E6B:
		    ProjectM.UI.CharacterHUDSettings characterHUDSettings = element.CharacterHUDSettings

		    if (constant22 >= healthColor)
                goto INSN_180EE6ECA
            endif

		    if (constant22 >= healthColor)
                goto INSN_180EE6EBF
            endif

		    if (constant22 >= healthColor)
                goto INSN_180EE6EB4
            endif

		    INSN_180EE6EB4:

		    INSN_180EE6EBF:

		    INSN_180EE6ECA:

		    INSN_180EE6ED5:
		    ProjectM.UI.CharacterHUDSettings characterHUDSettings2 = element.CharacterHUDSettings
		    UnityEngine.Color levelDiff_Above3OrMore = characterHUDSettings2.LevelDifferenceColorsData.LevelDiff_Above3OrMore

		    UnityEngine.Color32 color323 = UnityEngine.Color32.op_Implicit(levelDiff_Above3OrMore) //(Color c)
		    System.Int32 local52 = color323.rgba

		    StunShared.UI.UIHelper.SetColor()
		    return boolean
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	static System.Boolean UpdateAbilityCharge(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDEntry/Data& data)
		UnityEngine.UI.Image abilityCharge = element.AbilityCharge
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(abilityCharge, local4) //(Object x, Object y)

		if (boolean == False)

		    if (data.IsLocalPlayer != boolean)

		        if ( != boolean)

		            System.Single value = .Value

		            if (value < 1)
		                UnityEngine.UI.Image abilityCharge2 = element.AbilityCharge

		                UnityEngine.Transform transform = abilityCharge2.transform

		                UnityEngine.Transform parent = transform.parent
		                  = data.

		                StunShared.UI.UIHelper.SetActive()
		                UnityEngine.UI.Image abilityCharge3 = element.AbilityCharge

		                System.Single value2 = .Value

		                abilityCharge3.fillAmount = value2
		                UnityEngine.UI.Image abilityCharge4 = element.AbilityCharge

		                System.Single value3 = .Value

		                UnityEngine.Color green = UnityEngine.Color.green

		                UnityEngine.Color white = UnityEngine.Color.white
		                 += 680
		                //UNKNOWN CLASS OFFSET READ HERE
		                System.Int64 local22 = 1
		                return local22
		            endif
                    
		            UnityEngine.UI.Image abilityCharge5 = element.AbilityCharge
		            ulong local25 = 0

		            System.Boolean boolean2 = UnityEngine.Object.op_Inequality(abilityCharge5, local25) //(Object x, Object y)

		            if (boolean2 == False)
                        goto INSN_180EE6632
                    endif

		            if ( == 0)
                        goto INSN_180EE65FB
                    endif

		            System.Single value4 = .Value
		            UnityEngine.UI.Image abilityCharge6 = element.AbilityCharge

		            UnityEngine.Color color = .color

		            UnityEngine.Color green2 = UnityEngine.Color.green

		            System.Boolean boolean3 = UnityEngine.Color.op_Inequality()

		            if (boolean3 == False)
                        goto INSN_180EE65F2
                    endif
		            UnityEngine.UI.Image abilityCharge7 = element.AbilityCharge

		            UnityEngine.Transform transform2 = abilityCharge7.transform

		            UnityEngine.Transform parent2 = transform2.parent

		            StunShared.UI.UIHelper.SetActive()
		            UnityEngine.UI.Image abilityCharge8 = element.AbilityCharge

		            abilityCharge8.fillAmount = 1
		            UnityEngine.UI.Image abilityCharge9 = element.AbilityCharge

		            UnityEngine.Color green3 = UnityEngine.Color.green

		            abilityCharge9.set_color()

		            INSN_180EE65F2:

		            if ( != 0)
                        goto INSN_180EE6632
                    endif

		            INSN_180EE65FB:
		            System.Boolean m_Maskable = abilityCharge9.m_Maskable

		            UnityEngine.Transform transform3 = m_Maskable.transform
		            ulong local53 = 0

		            UnityEngine.Transform parent3 = transform3.parent
		            ulong local56 = 0

		            StunShared.UI.UIHelper.SetActive(parent3, local53, local56) //(Transform transform, GameObject& cachedGO, Boolean isActive)

		            INSN_180EE6632:
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Boolean UpdateAbilityCharge2(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDEntry/Data& data)
		UnityEngine.UI.Image abilityCharge2 = element.AbilityCharge2
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(abilityCharge2, local5) //(Object x, Object y)

		if (boolean == False)

		    if (data.IsLocalPlayer != boolean)

		        if ( != boolean)

		            System.Single value = .Value

		            if (value < 1)
		                UnityEngine.UI.Image abilityCharge22 = element.AbilityCharge2

		                UnityEngine.Transform transform = abilityCharge22.transform

		                UnityEngine.Transform parent = transform.parent
		                  = data.

		                StunShared.UI.UIHelper.SetActive()
		                UnityEngine.UI.Image abilityCharge23 = element.AbilityCharge2

		                System.Single value2 = .Value

		                abilityCharge23.fillAmount = value2
		                UnityEngine.UI.Image abilityCharge24 = element.AbilityCharge2

		                System.Single value3 = .Value

		                UnityEngine.Color cyan = UnityEngine.Color.cyan

		                UnityEngine.Color white = UnityEngine.Color.white
		                 += 680
		                //UNKNOWN CLASS OFFSET READ HERE
		                System.Int64 local23 = 1
		                return local23
		            endif
                    
		            UnityEngine.UI.Image abilityCharge25 = element.AbilityCharge2
		            ulong local26 = 0

		            System.Boolean boolean2 = UnityEngine.Object.op_Inequality(abilityCharge25, local26) //(Object x, Object y)

		            if (boolean2 == False)
                        goto INSN_180EE62D0
                    endif

		            if ( == 0)
                        goto INSN_180EE62A8
                    endif

		            System.Single value4 = .Value
		            UnityEngine.UI.Image abilityCharge26 = element.AbilityCharge2

		            UnityEngine.Color color = .color

		            UnityEngine.Color cyan2 = UnityEngine.Color.cyan

		            System.Boolean boolean3 = UnityEngine.Color.op_Inequality()

		            if (boolean3 == False)
                        goto INSN_180EE629F
                    endif
		            UnityEngine.UI.Image abilityCharge27 = element.AbilityCharge2

		            UnityEngine.Transform transform2 = abilityCharge27.transform

		            StunShared.UI.UIHelper.SetActive()
		            UnityEngine.UI.Image abilityCharge28 = element.AbilityCharge2

		            abilityCharge28.fillAmount = 1
		            UnityEngine.UI.Image abilityCharge29 = element.AbilityCharge2

		            UnityEngine.Color cyan3 = UnityEngine.Color.cyan

		            abilityCharge29.set_color()

		            INSN_180EE629F:

		            if ( != 0)
                        goto INSN_180EE62D0
                    endif

		            INSN_180EE62A8:
		            UnityEngine.UI.MaskableGraphic/CullStateChangedEvent m_OnCullStateChanged = abilityCharge29.m_OnCullStateChanged
		            ulong local50 = 0

		            UnityEngine.Transform transform3 = m_OnCullStateChanged.transform
		            ulong local53 = 0

		            StunShared.UI.UIHelper.SetActive(transform3, local50, local53) //(Transform transform, GameObject& cachedGO, Boolean isActive)

		            INSN_180EE62D0:
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Boolean UpdateEnergy(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDEntry/Data& data)
		ProjectM.HUDShowFlag healthHUDShowFlag = element.HealthHUDShowFlag

		System.Boolean boolean = ProjectM.UI.HUDShowFlagExtensions.ShouldShowHUD(healthHUDShowFlag, data) //(HUDShowFlag showFlag, Data& data)
		UnityEngine.UI.Image energyFill = element.EnergyFill
		ulong local8 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(energyFill, local8) //(Object x, Object y)

		if (boolean2 == False)

		    if (data.IsLocalPlayer != boolean2)

		        if ( != boolean2)

		            System.Single value = .Value
		            System.Single local12 = local11 / 25
		            ulong local13 = 0

		            if (local12 == local13)

		                if (boolean2 == True)
                            goto INSN_180EE6C35
                        endif
		            else
		                value = local12

		                if (boolean2 == True)

		                    if (boolean2 == True)
                                goto INSN_180EE6C35
                            endif
		                else
		                    value = local12
		                    local12 = value
		                endif
                        
		                UnityEngine.UI.Image energyFill2 = element.EnergyFill

		                System.Single value2 = .Value

		                StunShared.UI.UIHelper.SetFillAmount(energyFill2, value2) //(Image image, Single fillAmount)
		                System.Single local17 = local11 / 25
		                value2 = local17
		                UnityEngine.UI.Image energyFilledCaped = element.EnergyFilledCaped

		                StunShared.UI.UIHelper.SetFillAmount(energyFilledCaped, value2) //(Image image, Single fillAmount)
		                boolean2 = boolean
		                return boolean2
		            endif
                    
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Boolean UpdateName(ProjectM.UI.CharacterHUDEntry element, ProjectM.UI.CharacterHUDEntry/Data& data, ProjectM.UI.CharacterHUDSettings/TeamHUDSetting& teamSettings, System.Single levelDiff)
		ulong local5 = 0

		if (constant6 != local5)
		    ProjectM.HUDShowFlag nameHUDShowFlag = element.NameHUDShowFlag

		    System.Boolean boolean = ProjectM.UI.HUDShowFlagExtensions.ShouldShowHUD(nameHUDShowFlag, data) //(HUDShowFlag showFlag, Data& data)

		    if (boolean != False)

		        ProjectM.UI.TextFilterer textFilterer = ProjectM.UI.TextFilterer.Create()
		          = data.

		        System.String string = nameHUDShowFlag.ToString()
		        System.String empty = System.String.Empty

		        System.Boolean boolean2 = System.String.op_Inequality(string, empty) //(String a, String b)
		        ulong local19 = 0

		        if (boolean2 == False)

		            System.String string2 = StunLocalization.Localization.Get()
		        else
		              = data.
		            System.Byte byte0014 = data.Name.bytes.offset0032.byte0014

		            System.String string3 = string.ToString()

		            System.String string4 = string.FilterText()
		        endif
                

		        [instruction error - managed method being called is null]
		        TMPro.TextMeshProUGUI text = element.Text
		        ulong local34 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(text, local34) //(Object x, Object y)

		        if (boolean3 == False)
                    goto INSN_180EE7B55
                endif
		        TMPro.TextMeshProUGUI text2 = element.Text

		        System.String text3 = text2.text

		        System.Boolean boolean4 = System.String.op_Inequality(text3, string4) //(String a, String b)

		        if (local19 == boolean4)
                    goto INSN_180EE7AA8
                endif

		        if (local19 == 0)
                    goto INSN_180EE7A88
                endif
		        ulong local41 = 0
		        System.Int32 1 = 1

		        System.String string5 = string4.Substring(local41, 1) //(Int32 startIndex, Int32 length)

		        System.String string6 = string5.ToUpper()
		        System.Int32 1 = 1

		        System.String string7 = string4.Substring(1) //(Int32 startIndex)

		        System.String string8 = string7.ToLower()

		        System.String string9 = System.String.Concat(string6, string8) //(String str0, String str1)

		        INSN_180EE7A88:
		        TMPro.TextMeshProUGUI text4 = element.Text

		        text4.text = string9

		        INSN_180EE7AA8:
		        TMPro.TextMeshProUGUI text5 = element.Text

		        if (constant33 == 3)
                    goto INSN_180EE7ABB
                endif
		        UnityEngine.Color nameColor = teamSettings.NameColor

		        INSN_180EE7ABB:

		        if (byte0014 >= nameColor)
                    goto INSN_180EE7B2C
                endif
		        ProjectM.UI.CharacterHUDSettings characterHUDSettings = element.CharacterHUDSettings

		        if (byte0014 >= nameColor)
                    goto INSN_180EE7B21
                endif

		        if (byte0014 >= nameColor)
                    goto INSN_180EE7B16
                endif

		        if (byte0014 >= nameColor)
                    goto INSN_180EE7B0B
                endif

		        INSN_180EE7B0B:

		        INSN_180EE7B16:

		        INSN_180EE7B21:

		        INSN_180EE7B2C:
		        ProjectM.UI.CharacterHUDSettings characterHUDSettings2 = element.CharacterHUDSettings

		        UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		        System.Int32 local64 = color32.rgba

		        StunShared.UI.UIHelper.SetColor()

		        INSN_180EE7B55:
		    else
		        ulong local65 = 0
		    endif
            
		    return local65
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Void .ctor()
		this.levelTierLess = 5
		this.LevelTierAbove1 = 4294967293
		this.LevelTierAbove2 = 4294967289
		this.LevelTierMax = 4294967286

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant37 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant37' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local14[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDEntry>()
		local17[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance>()
		local17[1] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDEntry/Data>()
		local17[2] = componentType4
		entityQueryDesc2.All = local17

		[instruction error - managed method being called is null]
		this.<>CharacterHUDMapper_entityQuery = constant64
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local24 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local24, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterHUDMapper/ProjectM.UI.<>c__DisplayClass_CharacterHUDMapper.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local25 = 0
		ulong local26 = 0
		System.Int32 constant70 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CharacterHUDMapper", {'constant70' (constant value of type System.UInt16)}, local25, local26) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CharacterHUDMapper_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.UICanvasBase>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCharacterHUDMapper_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDEntry>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.CharacterHUDEntry/Data>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()


