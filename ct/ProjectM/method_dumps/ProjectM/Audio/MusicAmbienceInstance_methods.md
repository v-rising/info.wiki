Type: MusicAmbienceInstance


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.MusicAmbienceInstance
	System.Void Initialize(ProjectM.Audio.StudioManagerSystem studioManagerSystem, System.Guid eventGuid, System.String trackParameterName)
		this._StudioManagerSystem = studioManagerSystem
		this._TrackParameterName = trackParameterName
		this._EventGuid = constant1
		ulong local4 = 0
		this._EventInstance = local4
		this._NewData = local4
		this._NewData.RainingAmount = local4
		this._CurrentData = local4
		this._CurrentData.RainingAmount = local4
		this.Play = True
		this.OverrideData = local4
		this.OverrideData.has_value = local4
		this. = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.MusicAmbienceInstance
	System.Void SetData(ProjectM.Audio.MusicAmbienceData data)
		this._NewData = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.MusicAmbienceInstance
	System.Void Stop()

		System.Boolean isValid = .isValid()

		if (isValid != False)
		    System.Int32 1 = 1

		    FMOD.RESULT rESULT = .stop(1) //(STOP_MODE mode)

		    FMOD.RESULT rESULT2 = .release()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.MusicAmbienceInstance
	ProjectM.Audio.MusicAmbienceData GetNewData()

		if ("{il2cpp array field il2cppMethodInfo->}" == 0)
		    this._StudioManagerSystem = 
		    return this
		endif
        

		T value = .Value
		this._StudioManagerSystem = constant10
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.MusicAmbienceInstance
	System.Void Update()
		System.Boolean play = this.Play

		System.Boolean isValid = .isValid()

		if (play == False)

		    if (isValid != False)
		        System.Int32 1 = 1

		        FMOD.RESULT rESULT = .stop(1) //(STOP_MODE mode)

		        FMOD.RESULT rESULT2 = .release()
		    endif
            
		    return
		endif
        

		if (isValid == False)
            goto INSN_1835D8475
        endif

		FMOD.RESULT playbackState = .getPlaybackState()

		if (playbackState != 0)
            goto INSN_1835D84AF
        endif

		if (local2 == 2)
            goto INSN_1835D84A4
        endif

		if (local2 != 4)
            goto INSN_1835D84AF
        endif

		INSN_1835D8475:
		//UNKNOWN CLASS OFFSET READ HERE
		System.Guid _EventGuid = this._EventGuid

		System.Boolean boolean = .TryCreateInstance()

		if (boolean != False)

		    INSN_1835D84A4:

		    FMOD.RESULT rESULT3 = .start()

		    INSN_1835D84AF:

		    this.SetParameters()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.MusicAmbienceInstance
	System.Void SetParameters()
		ulong local1 = 0

		if ( == local1)
		else

		    T value = .Value
		endif
        

		if ( != local1)
            goto INSN_1835D8280
        endif

		if ( != local1)
            goto INSN_1835D8280
        endif

		if ( != local1)
            goto INSN_1835D8280
        endif

		if ( == local1)
            goto INSN_1835D8381
        endif

		INSN_1835D8280:
		this._CurrentData = 0

		FMOD.RESULT rESULT = .setParameterByName()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		FMOD.RESULT rESULT2 = .setParameterByName()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		FMOD.RESULT rESULT3 = .setParameterByName()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		FMOD.RESULT rESULT4 = .setParameterByName()

		INSN_1835D8381:
		return
		throw new System.NullReferenceException()


