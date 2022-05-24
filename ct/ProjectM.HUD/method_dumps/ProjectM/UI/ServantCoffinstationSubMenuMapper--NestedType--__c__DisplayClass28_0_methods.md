Type: <>c__DisplayClass28_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass28_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass28_0
	System.Void <HandleEditNameClicked>b__0()
		ProjectM.UI.ServantCoffinstationSubMenuMapper <>4__this = this.<>4__this
		ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup = <>4__this._ChangeNamePopup
		TMPro.TMP_InputField nameInputField = _ChangeNamePopup.NameInputField
		System.String m_Text = nameInputField.m_Text

		System.String string = System.String.Concat("NameInputField: ", m_Text) //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		ProjectM.UI.ServantCoffinstationSubMenuMapper <>4__this2 = this.<>4__this
		ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup2 = <>4__this2._ChangeNamePopup
		TMPro.TMP_InputField nameInputField2 = _ChangeNamePopup2.NameInputField
		System.String m_Text2 = nameInputField2.m_Text
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern(m_Text2, "[
        	]+", 2) //(String& input, String regexPattern, RegexOptions options)
		ulong local16 = 0

		Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult(m_Text2, local16) //(String name, ValidNameMode nameMode)

		if (validNameResult == 1)
		    ProjectM.UI.ServantCoffinstationSubMenuMapper <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this3.EntityManager
		    ProjectM.UI.ServantCoffinstationSubMenuMapper <>4__this4 = this.<>4__this
		    ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup _ChangeNamePopup3 = <>4__this4._ChangeNamePopup
		    TMPro.TMP_InputField nameInputField3 = _ChangeNamePopup3.NameInputField
		    System.String m_Text3 = nameInputField3.m_Text
		    Unity.Entities.Entity targetWorkstationEntity = this.targetWorkstationEntity

		    ProjectM.EventHelper.TrySendChangeServantNameEvent(entityManager, targetWorkstationEntity, m_Text3) //(EntityManager entityManager, Entity target, String name)
		endif
        
		return
		throw new System.NullReferenceException()


