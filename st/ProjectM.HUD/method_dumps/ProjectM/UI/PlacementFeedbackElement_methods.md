Type: PlacementFeedbackElement


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlacementFeedbackElement
	System.Void SetData(Unity.Entities.EntityManager entityManager, System.Boolean isPlacing, System.Boolean allRequirementsMet, ProjectM.UI.AnalyzeBloodFountainPlacement analyzeData, SingletonAccessor`1<ProjectM.HUD.BloodFountainPlacementFeedbackSettingsSingleton> placementFeedbackSettingsAccessor)
		ulong local6 = 0

		System.Boolean boolean = .HasSingleton()

		UnityEngine.GameObject gameObject = base.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, boolean) //(GameObject gameObject, Boolean isActive)

		if (boolean != False)

		    T singleton = .GetSingleton()
		      = .

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.DynamicBuffer`1<ProjectM.HUD.BloodFountainPlacementFeedbackLevel> buffer = .GetBuffer<ProjectM.HUD.BloodFountainPlacementFeedbackLevel>()

		    System.Int32 length = .Length
		    UnityEngine.RectTransform loadSpinner = this.LoadSpinner
		    System.Boolean local19 =  == 0

		    [instruction error - managed method being called is null]
		    LocalizedText calcText = this.CalcText

		    StunShared.UI.UIHelper.SetActive<LocalizedText>(calcText, local19) //(T behaviour, Boolean isActive)
		    LocalizedText calcText2 = this.CalcText

		    calcText2.Set()
		    System.Single local24 =  / 225
		    ulong local25 = 0

		    if ( != 0)
		        ulong local26 = 0
		    endif
            
		    LocalizedText messageText = this.MessageText

		    StunShared.UI.UIHelper.SetActive<LocalizedText>(messageText, local25) //(T behaviour, Boolean isActive)
		    LocalizedText statusText = this.StatusText

		    StunShared.UI.UIHelper.SetActive<LocalizedText>(statusText, local25) //(T behaviour, Boolean isActive)

		    if (local25 == 0)
                goto INSN_180832127
            endif

		    if (length <= 0)
                goto INSN_180832127
            endif

		    T item = .Item
		      = .
		      = .
		    local25 += 1

		    T item2 = .Item
		      = .
		      = .

		    System.String string = .GetString()

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    ulong local43 = 0
		    System.Int32 1 = 1

		    System.Double double = System.Math.Round(local43, 1) //(Double value, Int32 digits)
		    System.Single local47 = double * 100

		    System.Int32 int32 = UnityEngine.Mathf.RoundToInt(local47) //(Single f)

		    StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		    System.Single local51 = local33 * 100
		    System.String format = localizedKeyValue2.FloatValue.Format
		    System.Type _ValueType = localizedKeyValue2._ValueType

		    StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		    LocalizedText messageText2 = this.MessageText
		    StunLocalization.LocalizedKeyValue[] local61 = new StunLocalization.LocalizedKeyValue[3]
		    local61[0] = constant50
		    local61[0] = local40
		    local61[0] = local41
		    local61[0] = local42
		    local61[8] = constant58
		    local61[8] = local54
		    local61[8] = format
		    local61[8] = _ValueType
		    local61[16] = constant61
		    local61[16] = local58
		    local61[16] = local59
		    local61[16] = local60

		    messageText2.Set()
		    LocalizedText statusText2 = this.StatusText

		    statusText2.Set()
		    LocalizedText statusText3 = this.StatusText

		    statusText3.SetColor()

		    INSN_180832127:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlacementFeedbackElement
	System.Void Update()
		UnityEngine.RectTransform loadSpinner = this.LoadSpinner

		UnityEngine.GameObject gameObject = loadSpinner.gameObject

		System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		if (activeInHierarchy != False)
		    UnityEngine.RectTransform loadSpinner2 = this.LoadSpinner
		    ulong local7 = 0

		    System.Single deltaTime = UnityEngine.Time.deltaTime
		    ulong local9 = 0
		    System.Single local10 = deltaTime * 180
		    ulong local11 = 0

		    loadSpinner2.Rotate(local11, local9, local10) //(Single xAngle, Single yAngle, Single zAngle)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlacementFeedbackElement
	System.Void .ctor()

		base..ctor()
		return


