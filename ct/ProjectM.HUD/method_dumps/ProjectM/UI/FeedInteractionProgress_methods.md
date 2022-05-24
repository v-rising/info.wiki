Type: FeedInteractionProgress


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgress
	System.Void SetData(System.Single age, System.Single lifetime, ProjectM.InputFlag attack1, System.Boolean showAbortText, System.Boolean isRevive, System.Boolean isShareKnowledge, System.Nullable`1<ProjectM.BloodConsumeSource> bloodConsume, System.Nullable`1<ProjectM.Blood> blood, ProjectM.GameDataSystem gameDataSystem)
		UnityEngine.UI.Image progress = this.Progress
		ulong local11 = 0

		progress.fillAmount = age
		ulong local14 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		inputSystem.GetKeyInputMap()
		LocalizedText textAbort = this.TextAbort
		ulong local18 = 0

		UnityEngine.GameObject gameObject = textAbort.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, local18) //(GameObject gameObject, Boolean isActive)
		LocalizedText textAbort2 = this.TextAbort

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		System.Type _ValueType = localizedKeyValue._ValueType

		textAbort2.SetKeyValue()
		LocalizedText textFeed = this.TextFeed

		textFeed.Set()

		if ( != 0)

		    ProjectM.ManagedDataRegistry managedDataRegistry = textAbort2.ManagedDataRegistry

		    T value = textAbort2.Value
		      = .

		    System.Boolean boolean = .TryGet<ProjectM.UI.ManagedUnitBloodTypeData>()

		    if (boolean != False)
		        StunLocalization.LocalizationKey bloodType_VBlood = this.BloodType_VBlood
		          = boolean.

		        System.Boolean boolean2 = ProjectM.AssetGuid.op_Equality()
		        LocalizedText textFeed2 = this.TextFeed

		        if (boolean2 == False)
		              = boolean2.

		            System.String string = StunLocalization.Localization.Get(bloodType_VBlood, True) //(LocalizationKey key, Boolean logIfNotExists)

		            System.String string2 = System.String.Concat(string, ", ") //(String str0, String str1)

		            StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create(string, "blood") //(String key, String value)

		            textFeed2.SetKeyValue()

		            T value2 = textFeed2.Value
		        else
		              = boolean2.

		            System.String string3 = StunLocalization.Localization.Get(bloodType_VBlood, True) //(LocalizationKey key, Boolean logIfNotExists)

		            StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()

		            textFeed2.SetKeyValue()
		            LocalizedText textFeed3 = this.TextFeed

		            StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()

		            textFeed3.SetKeyValue()
		            LocalizedText textFeed4 = this.TextFeed
		            StunLocalization.LocalizationKey lKey_FeedVBlood = this.LKey_FeedVBlood

		            textFeed4.Set(lKey_FeedVBlood) //(LocalizationKey localizationKey)
		            return
		        endif
                

		        if ( != 0)

		            ProjectM.ManagedDataRegistry managedDataRegistry2 = textAbort2.ManagedDataRegistry

		            T value3 = .Value
		              = .
		              = .
		              = .
		              = .

		            System.Boolean boolean3 = .TryGet<ProjectM.UI.ManagedUnitBloodTypeData>(local11, local11) //(PrefabGUID prefabGUID, T& component)

		            if (boolean3 != False)
		                StunLocalization.LocalizationKey bloodType_VBlood2 = this.BloodType_VBlood
		                  = local11.

		                System.Boolean boolean4 = ProjectM.AssetGuid.op_Equality()
		                LocalizedText textFeed5 = this.TextFeed

		                if (boolean4 == False)
		                endwhile
                        
		                goto INSN_182B89610
                        
		                  = local11.

		                System.String string4 = StunLocalization.Localization.Get(bloodType_VBlood2, True) //(LocalizationKey key, Boolean logIfNotExists)

		                System.String string5 = System.String.Concat(string4, ", ") //(String str0, String str1)

		                StunLocalization.LocalizedKeyValue localizedKeyValue5 = StunLocalization.LocalizedKeyValue.Create(string4, "blood") //(String key, String value)

		                textFeed5.SetKeyValue()
		                LocalizedText textFeed6 = this.TextFeed

		                T value4 = .Value
		                  = .
		                  = .
		                  = .
		                  = .
		            endif
                    

		            System.String string6 = .ToString("N0") //(String format)

		            System.String string7 = System.String.Concat(string6, "%") //(String str0, String str1)

		            StunLocalization.LocalizedKeyValue localizedKeyValue6 = StunLocalization.LocalizedKeyValue.Create(string6, "quality") //(String key, String value)

		            textFeed6.SetKeyValue()

		            INSN_182B89610:
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgress
	System.Void Update()
		StunShared.UI.Motion2DInOut motion2DInOut = this.Motion2DInOut

		if (this.Show == False)
		    ulong local3 = 0

		    StunShared.UI.Evaluateable/State state = motion2DInOut.Evaluate(local3) //(Boolean show)
		    return
		endif
        

		StunShared.UI.Evaluateable/State state2 = motion2DInOut.Evaluate(True) //(Boolean show)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FeedInteractionProgress
	System.Void .ctor()

		base..ctor()
		return


