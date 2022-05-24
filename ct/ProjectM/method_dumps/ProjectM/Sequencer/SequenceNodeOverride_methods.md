Type: SequenceNodeOverride


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverride
	System.Int32 get_CurrentVersion()
		System.Int32 CurrentVersion = this.<CurrentVersion>k__BackingField
		return CurrentVersion



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverride
	System.Boolean ValidateVersion()
		System.Int32 _Version = this._Version

		System.Int32 currentVersion = this.CurrentVersion

		if (_Version == currentVersion)
		    ulong local3 = 0
		    return local3
		endif
        
		System.Int32 _Version2 = this._Version

		System.Int32 currentVersion2 = this.CurrentVersion

		this.OnVersionChange(_Version2, currentVersion2) //(Int32 previousVersion, Int32 newVersion)

		System.Int32 currentVersion3 = this.CurrentVersion
		this._Version = currentVersion3
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverride
	System.Void SetCurrentVersion()

		System.Int32 currentVersion = this.CurrentVersion
		this._Version = currentVersion
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverride
	System.Int32 GetHashFromObjectIfNotNull(System.Object obj)

		if (obj != 0)

		    [instruction error - managed method being called is null]
		    return constant2
		endif
        
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverride
	System.Void OnVersionChange(System.Int32 previousVersion, System.Int32 newVersion)



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceNodeOverride
	System.Void .ctor()

		this.OnVersionChange()
		return


