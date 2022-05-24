Type: SelectAbilityMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ProjectM.UI.SelectAbilityTab selectAbilityTab = this.SelectAbilityTab

		selectAbilityTab.InitializeUI()
		ProjectM.UI.SelectShapeshiftTab selectShapeshiftTab = this.SelectShapeshiftTab

		selectShapeshiftTab.InitializeUI()
		ProjectM.UI.SelectEmoteTab selectEmoteTab = this.SelectEmoteTab

		selectEmoteTab.InitializeUI()
		ProjectM.UI.SelectAbilityMenu/StateToView[] views = this.Views
		ulong local8 = 0

		while (local8 < views.Length)
		    ProjectM.UI.SelectAbilityMenu/<>c__DisplayClass7_0 enumeratorInstance = new ProjectM.UI.SelectAbilityMenu/<>c__DisplayClass7_0()

		    enumeratorInstance..ctor()
		    enumeratorInstance.<>4__this = this
		    ProjectM.UI.SelectAbilityMenu/StateToView[] views2 = this.Views
		    local8 += 1
		    ProjectM.UI.SelectAbilityMenu/StateToView local13 = views2[local8]
		    enumeratorInstance.view = local13
		    ProjectM.UI.SelectAbilityMenu/StateToView local14 = views2[local8]
		    enumeratorInstance.view.View = local14
		    ProjectM.UI.SimpleStunButton tabButton = enumeratorInstance.view.TabButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = tabButton.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(enumeratorInstance, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick.AddListener(unityAction) //(UnityAction call)
		    ProjectM.UI.SelectAbilityMenu/StateToView[] views3 = this.Views
		    local8 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenu
	System.Void .ctor()

		base..ctor()
		return


