Type: UIAudio


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudio
	static Unity.Entities.World GetDefaultWorld()
		  = .

		if (constant6 != 0)

		    [instruction error - managed method being called is null]

		    if (UIAudio != 0)
                goto INSN_1827DC567
            endif
		endif
        

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)
		. = world

		INSN_1827DC567:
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
                    
		            goto INSN_1827DC8B4
                    
		            System.Int32 0 = 0

		            [instruction error - managed method being called is null]

		            if (0 != 0)
                        goto INSN_1827DC8B4
                    endif

		            Stunlock.Fmod.FmodEventGuid fmodEventGuid = .ToFmodEventGuid()
		            ulong local14 = 0

		            [instruction error - managed method being called is null]

		            if (fmodEventGuid != 0)
                        goto INSN_1827DC8AF
                    endif
		              = .

		            if (constant27 == 0)
                        goto INSN_1827DC841
                    endif

		            [instruction error - managed method being called is null]

		            if (UIAudio != 0)
                        goto INSN_1827DC86B
                    endif

		            INSN_1827DC841:

		            Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)
		            . = world

		            INSN_1827DC86B:
		              = .

		            if (local2 == 0)
                        goto INSN_1827DC8AF
                    endif

		            [instruction error - managed method being called is null]

		            if (UIAudio == 0)
                        goto INSN_1827DC8AF
                    endif

		            [instruction error - managed method being called is null]

		            ProjectM.Audio.UIAudio.Play()

		            INSN_1827DC8AF:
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
                    
		            goto INSN_1827DCC54
                    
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
                        goto INSN_1827DC65B
                    endif
		        endif
                

		        Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)
		        . = world

		        INSN_1827DC65B:
		          = .

		        if (fmodEvent == 0)
                    goto INSN_1827DC69F
                endif

		        [instruction error - managed method being called is null]

		        if (UIAudio == 0)
                    goto INSN_1827DC69F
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
                    goto INSN_1827DC9A9
                endif
		    endif
            

		    Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)
		    . = world

		    INSN_1827DC9A9:
		      = .

		    if ( == 0)
                goto INSN_1827DC9EF
            endif

		    [instruction error - managed method being called is null]

		    if (UIAudio == 0)
                goto INSN_1827DC9EF
            endif

		    [instruction error - managed method being called is null]

		    ProjectM.Audio.UIAudio.Play()

		    INSN_1827DC9EF:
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


