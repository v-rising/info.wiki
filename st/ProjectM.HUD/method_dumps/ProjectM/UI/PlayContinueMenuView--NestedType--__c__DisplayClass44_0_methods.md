Type: <>c__DisplayClass44_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0
	System.Void <Update>b__2(NewServerListEntryComponent entry)
		ProjectM.UI.PlayContinueMenuView <>4__this = this.<>4__this
		ProjectM.UI.SimpleStunButton joinButton = <>4__this.JoinButton

		if ( != 0)

		    <>4__this.OnButtonClick_Join()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0
	System.Void <Update>b__3(NewServerListEntryComponent entry)
		ProjectM.UI.PlayContinueMenuView <>4__this = this.<>4__this
		  = entry.
		ProjectM.Shared.ServerHistory _ServerHistory = <>4__this._ServerHistory

		_ServerHistory.RemoveFromHistory()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayContinueMenuView/<>c__DisplayClass44_0
	System.Void <Update>b__5()
		ProjectM.UI.PlayContinueMenuView <>4__this = this.<>4__this
		ProjectM.UI.SimpleStunButton hostButton = <>4__this.HostButton

		if ( != 0)

		    <>4__this.OnButtonClick_Host()
		    return
		endif
        
		return
		throw new System.NullReferenceException()


