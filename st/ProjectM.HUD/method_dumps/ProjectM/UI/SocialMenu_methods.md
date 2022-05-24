Type: SocialMenu


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu
	System.Void StunShared.UI.IInitializeableUI.InitializeUI()
		ProjectM.UI.SocialMenu_MemberEntry social_MemberEntryPrefab = this.Social_MemberEntryPrefab
		UnityEngine.UI.GridLayoutGroup social_MemberEntryParent = this.Social_MemberEntryParent
		System.Action`2<ProjectM.UI.SocialMenu_MemberEntry,ProjectM.UI.SocialMenu_MemberEntry/Data> action = new System.Action`2<ProjectM.UI.SocialMenu_MemberEntry,ProjectM.UI.SocialMenu_MemberEntry/Data>()

		action..ctor(this, {'<StunShared.UI.IInitializeableUI.InitializeUI>b__11_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.SocialMenu_MemberEntry,ProjectM.UI.SocialMenu_MemberEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.SocialMenu_MemberEntry,ProjectM.UI.SocialMenu_MemberEntry/Data>()
		ulong local6 = 0

		gridSelectionGroup..ctor(social_MemberEntryPrefab, social_MemberEntryParent, action, local6, local6, local6) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.Social_MemberEntries = gridSelectionGroup



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__11_0(ProjectM.UI.SocialMenu_MemberEntry entry, ProjectM.UI.SocialMenu_MemberEntry/Data data)
		LocalizedText name = entry.Name

		name.ForceSet()
		entry.UserEntity = local6

		if (constant6 == 0)

		    if ( == constant6)
		        UnityEngine.UI.Image mutedIcon = entry.MutedIcon

		        [instruction error - managed method being called is null]
		    else
		    else
		        UnityEngine.UI.Image mutedIcon2 = entry.MutedIcon
		    endif
            
		endif
        

		[instruction error - managed method being called is null]
		StunShared.UI.Motion2DInOut motion = entry.Motion

		StunShared.UI.Evaluateable/State state = motion.Evaluate(True) //(Boolean show)
		return
		throw new System.NullReferenceException()


