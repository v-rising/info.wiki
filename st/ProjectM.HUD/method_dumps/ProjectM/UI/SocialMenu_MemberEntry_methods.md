Type: SocialMenu_MemberEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberEntry
	static System.Void RefreshData(ProjectM.UI.SocialMenu_MemberEntry entry, ProjectM.UI.SocialMenu_MemberEntry/Data data, ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.SocialMenu_MemberEntry,ProjectM.UI.SocialMenu_MemberEntry/Data> parent, System.Boolean showPanel)
		LocalizedText name = entry.Name

		name.ForceSet()
		entry.UserEntity = local7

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

		StunShared.UI.Evaluateable/State state = motion.Evaluate(showPanel) //(Boolean show)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenu_MemberEntry
	System.Void .ctor()

		base..ctor()
		return


