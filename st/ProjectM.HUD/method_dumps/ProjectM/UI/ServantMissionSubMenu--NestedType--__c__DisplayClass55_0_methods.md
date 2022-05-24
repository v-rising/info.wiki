Type: <>c__DisplayClass55_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu/<>c__DisplayClass55_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantMissionSubMenu/<>c__DisplayClass55_0
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__7()
		ProjectM.UI.ServantMissionSubMenu <>4__this = this.<>4__this
		System.Action`1<System.Int32> assignedServantRemoveButtonClicked = <>4__this.AssignedServantRemoveButtonClicked

		if (assignedServantRemoveButtonClicked != 0)
		    MissionServantEntry entry = this.entry
		    System.Int32 entryIndex = entry.EntryIndex

		    assignedServantRemoveButtonClicked.Invoke(entryIndex) //(T obj)
		    return
		endif
        
		return
		throw new System.NullReferenceException()


