Type: VoiceEventBuilder


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceEventBuilder
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, ProjectM.Sequencer.SequenceEditorObject sequenceEditorObject)

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()

		Stunlock.Sequencer.SequencerEventBuilder.ConvertParameter()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceEventBuilder
	static System.Boolean TryGetEventFromVoiceMapping(ProjectM.PrefabGUID voiceType, ProjectM.VoiceMapping voiceMapping, Stunlock.Fmod.FmodEventGuid& eventGuid, System.Boolean& cueOnStop, System.Boolean& forceStop)
		ulong local6 = 0
		System.Int32 local7 = voiceType.GuidHash
		ProjectM.VoiceMapping/Voice[] voices = voiceMapping.Voices
		System.Int32 length = voices.Length

		if (local6 < length)
		    local6 += 1
		    ProjectM.VoiceMapping/Voice local10 = voices[local6]
		    ProjectM.VoiceMapping/Voice local11 = voices[local6]
		    ProjectM.VoiceMapping/Voice local12 = voices[local6]
		    ProjectM.VoiceMapping/Voice local13 = voices[local6]
		    System.Boolean cueOnStop = local13.CueOnStop

		    ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString()
		    System.Int32 local18 = prefabGUID.GuidHash

		    [instruction error - managed method being called is null]

		    if (prefabGUID == 0)
		        local6 += 1
		    endif
            

		    Stunlock.Fmod.FmodEventGuid fmodEventGuid = .ToFmodEventGuid()
		    eventGuid.Value = constant9
		    cueOnStop.m_value = 0
		    return True
		endif
        
		ulong local21 = 0
		eventGuid.Value = local21
		eventGuid. = local21
		cueOnStop.m_value = local21
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceEventBuilder
	static FMOD.RESULT ProgrammerSoundCallback(FMOD.Studio.EVENT_CALLBACK_TYPE type, System.IntPtr _event, System.IntPtr parameters)
		. = 18446744073709551614
		System.UInt32 local3 = type.value__
		ulong local5 = 0

		if (local3 == 128)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PROGRAMMER_SOUND_PROPERTIES' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Object object = System.Runtime.InteropServices.Marshal.PtrToStructure(parameters, typeFromHandle) //(IntPtr ptr, Type structureType)
		    local10 = object

		    System.String string = FMOD.StringWrapper.op_Implicit()
		    Stunlock.Fmod.StudioManager _StudioManager = ProjectM.Sequencer.VoiceEventBuilder._StudioManager
		    FMOD.Studio.System studioSystem = _StudioManager.studioSystem

		    FMOD.RESULT soundInfo = .getSoundInfo()
		    System.Int32 local17 = soundInfo.value__
		    System.Int32 local19 = soundInfo.value__

		    System.Boolean boolean = ProjectM.Sequencer.VoiceEventBuilder.ERRCHECK()

		    if (boolean != False)
		        Stunlock.Fmod.StudioManager _StudioManager2 = ProjectM.Sequencer.VoiceEventBuilder._StudioManager
		        FMOD.System coreSystem = _StudioManager2.coreSystem

		        FMOD.RESULT rESULT = .createSound()
		        System.Int32 local26 = rESULT.value__
		        System.Int32 local28 = rESULT.value__

		        System.Boolean boolean2 = ProjectM.Sequencer.VoiceEventBuilder.ERRCHECK()

		        if (boolean2 != False)

		            System.Runtime.InteropServices.Marshal.StructureToPtr<FMOD.Studio.PROGRAMMER_SOUND_PROPERTIES>()

		            UnityEngine.Debug.LogException()
		        else
		        endif
                
		    endif
            
		    return local17
		endif
        

		if (local3 == 256)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'PROGRAMMER_SOUND_PROPERTIES' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Object object2 = System.Runtime.InteropServices.Marshal.PtrToStructure(parameters, typeFromHandle2) //(IntPtr ptr, Type structureType)
		    local37 = object2

		    FMOD.RESULT rESULT2 = .release()
		    System.Int32 local40 = rESULT2.value__

		    System.Boolean boolean3 = ProjectM.Sequencer.VoiceEventBuilder.ERRCHECK()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceEventBuilder
	static System.Boolean ERRCHECK(FMOD.RESULT result, System.String sender, System.Object attachedLogData)

		if (constant11 != 0)
		    System.String[] local3 = new System.String[8]

		    if ("FMOD Error (" != 0)

		        if ("FMOD Error (" == 0)
                    goto INSN_1827257B0
                endif
		    endif
            
		    local3[0] = "FMOD Error ("
		      = attachedLogData.

		    if ("FMOD Error (" == 0)
                goto INSN_18272559C
            endif

		    if ("FMOD Error (" == 0)
                goto INSN_1827257D0
            endif

		    INSN_18272559C:
		    local3[1] = "FMOD Error ("

		    if ("): " == 0)
                goto INSN_1827255E0
            endif

		    if ("): " == 0)
                goto INSN_1827257F0
            endif

		    INSN_1827255E0:
		    local3[2] = "): "

		    System.String string = FMOD.Error.String()

		    if (string == 0)
                goto INSN_182725624
            endif

		    if (string == 0)
                goto INSN_182725810
            endif

		    INSN_182725624:
		    local3[3] = string

		    if ("
            Sender: " == 0)
                goto INSN_182725668
            endif

		    if ("
            Sender: " == 0)
                goto INSN_182725830
            endif

		    INSN_182725668:
		    local3[4] = "
            Sender: "

		    if (sender == 0)
                goto INSN_18272569E
            endif

		    if ("
            Sender: " == 0)
                goto INSN_182725850
            endif

		    INSN_18272569E:
		    local3[5] = sender

		    if (", Attached Data: " == 0)
                goto INSN_1827256E2
            endif

		    if (", Attached Data: " == 0)
                goto INSN_182725870
            endif

		    INSN_1827256E2:
		    local3[6] = ", Attached Data: "

		    if (attachedLogData != 0)
                goto INSN_182725709
            endif

		    INSN_182725709:

		    System.String string2 = attachedLogData.ToString()

		    if (string2 == 0)
                goto INSN_18272573C
            endif

		    if (string2 == 0)
                goto INSN_182725890
            endif

		    INSN_18272573C:
		    local3[7] = string2

		    System.String string3 = System.String.Concat(local3) //(String[] values)

		    UnityEngine.Debug.LogError(string3) //(Object message)
		endif
        
		System.Boolean local11 = local4 == 0
		return local11
		throw new System.NullReferenceException()

		INSN_1827257B0:

		INSN_1827257D0:

		INSN_1827257F0:

		INSN_182725810:

		INSN_182725830:

		INSN_182725850:

		INSN_182725870:

		INSN_182725890:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceEventBuilder
	Stunlock.Sequencer.NodeTypeEnum GetNodeType()
		return 7



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceEventBuilder
	System.String GetDebugName()

		if (constant1 == 0)
		endif
        
		ProjectM.PrefabGUID voiceType = this.VoiceType

		System.String string = System.String.Format("Voice ({0})", voiceType) //(String format, Object arg0)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceEventBuilder
	System.Void .ctor()

		base.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceEventBuilder
	static System.Void .cctor()
		FMOD.Studio.EVENT_CALLBACK eVENT_CALLBACK = new FMOD.Studio.EVENT_CALLBACK()
		ulong local2 = 0

		eVENT_CALLBACK..ctor(local2, {'ProgrammerSoundCallback' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.Sequencer.VoiceEventBuilder._StudioManager = eVENT_CALLBACK


