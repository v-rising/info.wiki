Type: UIAudio


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudio
	static Unity.Entities.World GetDefaultWorld()
		  = .

		if (constant6 != 0)

		    [instruction error - managed method being called is null]

		    if (UIAudio != 0)
                goto INSN_180FDF7D7
            endif
		endif
        

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)
		. = world

		INSN_180FDF7D7:
		  = .
		return constant14



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudio
	static System.Void Play(ProjectM.UISoundMapping soundMapping, ProjectM.UISoundType soundType)
		System.Int32 local2 = soundType.value__
		ulong local3 = 0
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(soundMapping, local5) //(Object x, Object y)

		if (boolean == False)

		    if (local2 != 0)
		        ProjectM.UISoundMapping/UISound[] sounds = soundMapping.Sounds
		        ulong local8 = 0
		        System.Int32 length = sounds.Length

		        while (local8 < length)
		            System.Int32 0 = 0

		            if ("{il2cpp array field local7->}" != local2)
		                local8 += 1
		            endwhile
                    
		            goto INSN_180FDFB24
                    
		            System.Int32 0 = 0

		            [instruction error - managed method being called is null]

		            if (0 != 0)
                        goto INSN_180FDFB24
                    endif

		            Stunlock.Fmod.FmodEventGuid fmodEventGuid = .ToFmodEventGuid()
		            ulong local14 = 0

		            [instruction error - managed method being called is null]

		            if (fmodEventGuid != 0)
                        goto INSN_180FDFB1F
                    endif
		              = .

		            if (constant27 == 0)
                        goto INSN_180FDFAB1
                    endif

		            [instruction error - managed method being called is null]

		            if (UIAudio != 0)
                        goto INSN_180FDFADB
                    endif

		            INSN_180FDFAB1:

		            Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)
		            . = world

		            INSN_180FDFADB:
		              = .

		            if (local2 == 0)
                        goto INSN_180FDFB1F
                    endif

		            [instruction error - managed method being called is null]

		            if (UIAudio == 0)
                        goto INSN_180FDFB1F
                    endif

		            [instruction error - managed method being called is null]

		            ProjectM.Audio.UIAudio.Play()

		            INSN_180FDFB1F:
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudio
	static System.Void Play(Unity.Entities.EntityManager entityManager, ProjectM.UISoundMapping soundMapping, ProjectM.UISoundType soundType)
		System.Int32 local3 = soundType.value__
		ulong local4 = 0
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(soundMapping, local6) //(Object x, Object y)

		if (boolean == False)

		    if (local3 != 0)
		        ProjectM.UISoundMapping/UISound[] sounds = soundMapping.Sounds
		        ulong local9 = 0
		        System.Int32 length = sounds.Length

		        while (local9 < length)
		            System.Int32 0 = 0

		            if ("{il2cpp array field local8->}" != local3)
		                local9 += 1
		            endwhile
                    
		            goto INSN_180FDFEC4
                    
		            System.Int32 0 = 0

		            Stunlock.Fmod.FmodEventGuid fmodEventGuid = .ToFmodEventGuid()

		            ProjectM.Audio.UIAudio.Play()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudio
	static System.Void Play(Stunlock.Fmod.FmodEvent fmodEvent)

		[instruction error - managed method being called is null]

		if ( == 0)

		    Stunlock.Fmod.FmodEventGuid fmodEventGuid = .ToFmodEventGuid()
		    ulong local4 = 0

		    [instruction error - managed method being called is null]

		    if (fmodEventGuid == 0)
		          = .

		        if (constant12 != 0)

		            [instruction error - managed method being called is null]

		            if (UIAudio != 0)
                        goto INSN_180FDF8CB
                    endif
		        endif
                

		        Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)
		        . = world

		        INSN_180FDF8CB:
		          = .

		        if (fmodEvent == 0)
                    goto INSN_180FDF90F
                endif

		        [instruction error - managed method being called is null]

		        if (UIAudio == 0)
                    goto INSN_180FDF90F
                endif

		        [instruction error - managed method being called is null]

		        ProjectM.Audio.UIAudio.Play()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudio
	static System.Void Play(Stunlock.Fmod.FmodEventGuid fmodGuid)
		ulong local1 = 0

		[instruction error - managed method being called is null]

		if (local1 == 0)
		      = .

		    if (constant9 != 0)

		        [instruction error - managed method being called is null]

		        if (UIAudio != 0)
                    goto INSN_180FDFC19
                endif
		    endif
            

		    Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)
		    . = world

		    INSN_180FDFC19:
		      = .

		    if ( == 0)
                goto INSN_180FDFC5F
            endif

		    [instruction error - managed method being called is null]

		    if (UIAudio == 0)
                goto INSN_180FDFC5F
            endif

		    [instruction error - managed method being called is null]

		    ProjectM.Audio.UIAudio.Play()

		    INSN_180FDFC5F:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudio
	static System.Void Play(Unity.Entities.EntityManager entityManager, Stunlock.Fmod.FmodEventGuid fmodGuid)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		if (local2 == 0)
		    Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'UISoundEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		    local5[0] = componentType

		    Unity.Entities.Entity entity = .CreateEntity(local5) //(ComponentType[] types)

		    .SetComponentData<ProjectM.Audio.UISoundEvent>()
		endif
        
		return
		throw new System.NullReferenceException()


