Type: TargetInfoParent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParent
	System.Void UpdateTarget(ProjectM.UI.TargetInfoParent/Data target, ProjectM.GameDataSystem gameDataSystem, Unity.Entities.EntityManager entityManager, System.Int32 levelTierLess, System.Int32 levelTierEven, System.Int32 LevelTierAbove1, System.Int32 LevelTierAbove2, System.Int32 LevelTierMax)
		StunShared.UI.Motion2DInOut motion2DInOut = this.Motion2DInOut
		ulong local11 = 0
		ulong local12 = 0
		  = target.

		if (constant13 != local11)

		    StunShared.UI.Evaluateable/State state = motion2DInOut.Evaluate(True) //(Boolean show)

		    if ( != local11)

		        if ( != local11)

		            System.Single value = .Value

		            System.Single value2 = .Value
		        endif
                
		        ProjectM.UI.CharacterHUDEntry info = this.Info
		        UnityEngine.UI.Image image = info.Image
		          = target.
		        System.Single healthFill = target.HealthFill

		        StunShared.UI.UIHelper.SetFillAmount(image, healthFill) //(Image image, Single fillAmount)
		        ProjectM.UI.CharacterHUDEntry info2 = this.Info
		        UnityEngine.UI.Image recentDamageTakenImage = info2.RecentDamageTakenImage
		          = target.
		        System.Single recentDamageTakenFill = target.RecentDamageTakenFill

		        StunShared.UI.UIHelper.SetFillAmount(recentDamageTakenImage, recentDamageTakenFill) //(Image image, Single fillAmount)
		        ProjectM.UI.CharacterHUDEntry info3 = this.Info
		        UnityEngine.UI.Image absorbImage = info3.AbsorbImage
		          = target.
		        System.Single absorbFill = target.AbsorbFill

		        StunShared.UI.UIHelper.SetFillAmount(absorbImage, absorbFill) //(Image image, Single fillAmount)
		        ProjectM.UI.CharacterHUDEntry info4 = this.Info
		        UnityEngine.UI.Image recoveryImage = info4.RecoveryImage
		          = target.
		        System.Single recoveryFill = target.RecoveryFill

		        StunShared.UI.UIHelper.SetFillAmount(recoveryImage, recoveryFill) //(Image image, Single fillAmount)
		        ProjectM.UI.CharacterHUDEntry info5 = this.Info
		          = target.
		        ProjectM.UI.CharacterHUDSettings characterHUDSettings = info5.CharacterHUDSettings

		        ProjectM.UI.CharacterHUDSettings/TeamHUDSetting teamHUDSetting = recoveryImage.GetTeamHUDSetting()
		        ProjectM.UI.CharacterHUDEntry info6 = this.Info
		        UnityEngine.UI.Image frameImage = info6.FrameImage
		        System.Single single = teamHUDSetting.HealthColor.a

		        UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		        System.Int32 local54 = color32.rgba

		        StunShared.UI.UIHelper.SetColor()
		        ProjectM.UI.CharacterHUDEntry info7 = this.Info
		        UnityEngine.UI.Image recentDamageTakenImage2 = info7.RecentDamageTakenImage

		        UnityEngine.Color32 color322 = UnityEngine.Color32.op_Implicit()
		        System.Int32 local60 = color322.rgba

		        StunShared.UI.UIHelper.SetColor()
		          = target.
		        ProjectM.UI.CharacterHUDEntry info8 = this.Info

		        if (color322 != 0)
                    goto INSN_180FC6D17
                endif
		          = target.
		        local62 = local63

		        if (color322 == 3)
                    goto INSN_180FC6C43
                endif

		        INSN_180FC6C43:

		        if (local12 >= single)
                    goto INSN_180FC6CF4
                endif

		        if (local12 >= single)
                    goto INSN_180FC6CD1
                endif

		        if (local12 >= single)
                    goto INSN_180FC6CAE
                endif
		        ProjectM.UI.CharacterHUDSettings characterHUDSettings2 = info8.CharacterHUDSettings

		        INSN_180FC6CAE:
		        ProjectM.UI.CharacterHUDSettings characterHUDSettings3 = info8.CharacterHUDSettings

		        INSN_180FC6CD1:
		        ProjectM.UI.CharacterHUDSettings characterHUDSettings4 = info8.CharacterHUDSettings

		        INSN_180FC6CF4:
		        ProjectM.UI.CharacterHUDSettings characterHUDSettings5 = info8.CharacterHUDSettings

		        INSN_180FC6D17:
		        ProjectM.UI.CharacterHUDSettings characterHUDSettings6 = info8.CharacterHUDSettings
		        UnityEngine.UI.Image image2 = info8.Image
		        UnityEngine.Color levelDiff_Above3OrMore = characterHUDSettings6.LevelDifferenceColorsData.LevelDiff_Above3OrMore

		        UnityEngine.Color32 color323 = UnityEngine.Color32.op_Implicit(levelDiff_Above3OrMore) //(Color c)
		        System.Int32 local83 = color323.rgba

		        StunShared.UI.UIHelper.SetColor()

		        if ( == local11)
                    goto INSN_180FC6D63
                endif
		          = target.

		        INSN_180FC6D63:
		        ProjectM.UI.CharacterHUDEntry info9 = this.Info
		        LocalizedText levelText = info9.LevelText

		        UnityEngine.GameObject gameObject = levelText.gameObject

		        if (local11 == 0)
                    goto INSN_180FC6D9C
                endif

		        INSN_180FC6D9C:

		        StunShared.UI.UIHelper.SetActive(gameObject, local11) //(GameObject gameObject, Boolean isActive)
		        ProjectM.UI.CharacterHUDEntry info10 = this.Info
		        UnityEngine.UI.Image levelBackground = info10.LevelBackground

		        UnityEngine.GameObject gameObject2 = levelBackground.gameObject

		        if (local11 == 0)
                    goto INSN_180FC6DDB
                endif

		        INSN_180FC6DDB:

		        StunShared.UI.UIHelper.SetActive(gameObject2, local11) //(GameObject gameObject, Boolean isActive)
		        UnityEngine.UI.Image skullIcon = this.SkullIcon

		        UnityEngine.GameObject gameObject3 = skullIcon.gameObject

		        if (local11 == 0)
                    goto INSN_180FC6E0A
                endif

		        INSN_180FC6E0A:

		        StunShared.UI.UIHelper.SetActive(gameObject3, local11) //(GameObject gameObject, Boolean isActive)

		        if (local11 == 0)
                    goto INSN_180FC707A
                endif
		        ProjectM.UI.CharacterHUDEntry info11 = this.Info
		        LocalizedText levelText2 = info11.LevelText

		        System.Single value3 = .Value

		        System.String string = .ToString("N0") //(String format)

		        levelText2.ForceSet(string) //(String text)
		        ProjectM.UI.CharacterHUDEntry info12 = this.Info
		          = target.

		        if (string == 3)
                    goto INSN_180FC6EC3
                endif
		        LocalizedText levelText3 = info12.LevelText

		        INSN_180FC6EC3:

		        if (local12 >= value3)
                    goto INSN_180FC6FAF
                endif

		        if (local12 >= value3)
                    goto INSN_180FC6F86
                endif

		        if (local12 >= value3)
                    goto INSN_180FC6F5D
                endif

		        if (local12 >= value3)
                    goto INSN_180FC6F34
                endif
		        StunLocalization.LocalizedString _LocalizedString = levelText3._LocalizedString
		          = levelText3.
		          = _LocalizedString.

		        INSN_180FC6F34:
		        StunLocalization.LocalizedString _LocalizedString2 = levelText3._LocalizedString
		          = levelText3.
		          = _LocalizedString2.

		        INSN_180FC6F5D:
		        StunLocalization.LocalizedString _LocalizedString3 = levelText3._LocalizedString
		          = levelText3.
		          = _LocalizedString3.

		        INSN_180FC6F86:
		        StunLocalization.LocalizedString _LocalizedString4 = levelText3._LocalizedString
		          = levelText3.
		          = _LocalizedString4.

		        INSN_180FC6FAF:
		        StunLocalization.LocalizedString _LocalizedString5 = levelText3._LocalizedString
		          = levelText3.
		          = _LocalizedString5.

		        levelText3.SetColor()
		        ProjectM.UI.CharacterHUDEntry info13 = this.Info
		        UnityEngine.UI.Image levelImage = info13.LevelImage
		        ulong local116 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(levelImage, local116) //(Object x, Object y)

		        if (boolean == False)
                    goto INSN_180FC707A
                endif
		        ProjectM.UI.CharacterHUDEntry info14 = this.Info
		        LocalizedText levelText4 = info14.LevelText
		        UnityEngine.UI.Image levelImage2 = info14.LevelImage

		        UnityEngine.Color color = .GetColor()

		        UnityEngine.Color32 color324 = UnityEngine.Color32.op_Implicit()
		        System.Int32 local127 = color324.rgba

		        StunShared.UI.UIHelper.SetColor()

		        INSN_180FC707A:

		        System.String string2 = .ToString()
		        System.String empty = System.String.Empty

		        System.Boolean boolean2 = System.String.op_Inequality(string2, empty) //(String a, String b)

		        if (boolean2 != False)
                    goto INSN_180FC70DC
                endif
		          = target.

		        System.String string3 = StunLocalization.Localization.Get()

		        INSN_180FC70DC:

		        System.String string4 = .ToString()
		        ulong local141 = 0
		        System.Int32 1 = 1

		        System.String string5 = string4.Substring(local141, 1) //(Int32 startIndex, Int32 length)

		        System.String string6 = string5.ToUpper()

		        System.String string7 = .ToString()
		        System.Int32 1 = 1

		        System.String string8 = string7.Substring(1) //(Int32 startIndex)

		        System.String string9 = string8.ToLower()

		        System.String string10 = System.String.Concat(string6, string9) //(String str0, String str1)
		        ProjectM.UI.CharacterHUDEntry info15 = this.Info
		        TMPro.TextMeshProUGUI text = info15.Text

		        System.String text2 = text.text

		        System.Boolean boolean3 = System.String.op_Inequality(text2, string10) //(String a, String b)

		        if (boolean3 == False)
                    goto INSN_180FC71C7
                endif
		        ProjectM.UI.CharacterHUDEntry info16 = this.Info
		        TMPro.TextMeshProUGUI text3 = info16.Text

		        text3.text = string10

		        INSN_180FC71C7:
		        LocalizedText text_BloodType = this.Text_BloodType

		        UnityEngine.GameObject gameObject4 = text_BloodType.gameObject

		        if ( == local11)
                    goto INSN_180FC71FB
                endif

		        [instruction error - managed method being called is null]
		        System.Boolean local164 = gameObject4 == 0

		        INSN_180FC71FB:

		        StunShared.UI.UIHelper.SetActive(gameObject4, local164) //(GameObject gameObject, Boolean isActive)

		        if ( == 0)
                    goto INSN_180FC7436
                endif

		        [instruction error - managed method being called is null]

		        if (gameObject4 != 0)
                    goto INSN_180FC7436
                endif

		        if (gameObject4 != 0)
                    goto INSN_180FC73ED
                endif

		        System.Single value4 = .Value
		        LocalizedText text_BloodType2 = this.Text_BloodType
		        StunLocalization.LocalizationKey bloodType_Normal = this.BloodType_Normal

		        text_BloodType2.Set(bloodType_Normal) //(LocalizationKey localizationKey)
		        LocalizedText text_BloodType3 = this.Text_BloodType
		        UnityEngine.Color bloodColor_Normal = this.BloodColor_Normal

		        text_BloodType3.SetColor(bloodColor_Normal) //(Color color)
		        LocalizedText text_BloodType4 = this.Text_BloodType

		        StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		        ulong local179 = 0
		        System.String format = localizedKeyValue.FloatValue.Format

		        text_BloodType4.SetKeyValue()
		        ulong local183 = 0

		        ProjectM.ManagedDataRegistry managedDataRegistry = localizedKeyValue.ManagedDataRegistry

		        System.Boolean boolean4 = localizedKeyValue.TryGet<ProjectM.UI.ManagedUnitBloodTypeData>(local183, local179) //(PrefabGUID prefabGUID, T& component)

		        if (boolean4 == False)
                    goto INSN_180FC7436
                endif
		        LocalizedText text_BloodType5 = this.Text_BloodType
		          = boolean4.

		        System.String string11 = StunLocalization.Localization.Get()

		        StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create(format, "name") //(String key, String value)

		        text_BloodType5.SetKeyValue()

		        INSN_180FC73ED:
		        LocalizedText text_BloodType6 = this.Text_BloodType
		        StunLocalization.LocalizationKey bloodType_VBlood = this.BloodType_VBlood

		        text_BloodType6.Set(bloodType_VBlood) //(LocalizationKey localizationKey)
		        LocalizedText text_BloodType7 = this.Text_BloodType
		        UnityEngine.Color bloodColor_VBlood = this.BloodColor_VBlood

		        text_BloodType7.SetColor(bloodColor_VBlood) //(Color color)

		        INSN_180FC7436:
		        LocalizedText text_Profession = this.Text_Profession
		        ulong local202 = 0

		        UnityEngine.GameObject gameObject5 = text_Profession.gameObject

		        StunShared.UI.UIHelper.SetActive(gameObject5, local202) //(GameObject gameObject, Boolean isActive)
		        LocalizedText text_Profession2 = this.Text_Profession

		        StunLocalization.LocalizationKey professionName = .GetProfessionName()

		        text_Profession2.Set()
		        return
		    endif
            
		    ulong local211 = 0

		    StunShared.UI.Evaluateable/State state2 = motion2DInOut.Evaluate(local211) //(Boolean show)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParent
	StunLocalization.LocalizationKey GetProfessionName(ProjectM.ServantType servantType)
		ulong local3 = 0
		ulong local4 = 0
		  = servantType.

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( == il2cppMethodInfo)
		        local4 += 1
		    else
		        local4 += 1
		    endif
            

		    .Dispose()

		    if (constant16 != 0)
                goto INSN_180FC684F
            endif

		    if (local4 == 0)
                goto INSN_180FC681E
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 75)
                goto INSN_180FC682A
            endif

		    INSN_180FC681E:
		    ulong local12 = 0

		    INSN_180FC682A:
		    return constant15
		    throw new System.NullReferenceException()

		    INSN_180FC684F:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.TargetInfoParent
	System.Void .ctor()

		base..ctor()
		return


