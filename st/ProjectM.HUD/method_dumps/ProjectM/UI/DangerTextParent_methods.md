Type: DangerTextParent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParent
	System.Void Initialize(Unity.Entities.EntityManager entityManager, ProjectM.PrefabCollectionSystem prefabCollectionSystem, Unity.Entities.Entity hybridEntity)
		this._EntityManager = entityManager

		.AddComponentObject(hybridEntity, this) //(Entity entity, Object componentData)
		this._PrefabCollectionSystem = prefabCollectionSystem
		this.CurrentDangerTextType = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParent
	System.Void Update()
		StunShared.UI.Motion2DInOut motion2DInOut = this.Motion2DInOut

		if (this.CurrentDangerTextType == 0)
		    ulong local3 = 0

		    StunShared.UI.Evaluateable/State state = motion2DInOut.Evaluate(local3) //(Boolean show)
		    return
		endif
        

		StunShared.UI.Evaluateable/State state2 = motion2DInOut.Evaluate(True) //(Boolean show)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParent
	System.Void ShowDangerText(ProjectM.UI.DangerTextType dangerTextType)
		this.CurrentDangerTextType = dangerTextType

		if (dangerTextType <= 5)
		    System.Int32 local2 = dangerTextType.value__
		    dangerTextType += constant2
		    LocalizedText dangerText = this.DangerText
		    LocalizedText dangerText2 = this.DangerText
		    LocalizedText dangerText3 = this.DangerText
		    LocalizedText dangerText4 = this.DangerText
		    LocalizedText dangerText5 = this.DangerText
		    StunLocalization.LocalizationKey lKey_Silver = this.LKey_Silver

		    dangerText5.Set(lKey_Silver) //(LocalizationKey localizationKey)
		endif
        
		return
		LocalizedText dangerText6 = this.DangerText
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParent
	System.Void Hide()
		this.CurrentDangerTextType = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DangerTextParent
	System.Void .ctor()

		base..ctor()
		return


