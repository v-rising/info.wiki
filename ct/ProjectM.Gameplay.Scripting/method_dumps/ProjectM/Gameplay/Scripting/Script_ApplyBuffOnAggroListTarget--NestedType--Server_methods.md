Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		. = 18446744073709551614
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget_DataServer>()

		Unity.Entities.Entity owner = game.GetOwner()

		Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> buffer = .GetBuffer<ProjectM.AggroBuffer>()
		ulong local9 = 0

		[instruction error - managed method being called is null]
		ulong local10 = 0

		Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		  = component2.

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current
		      = .

		    ProjectM.VampireTag component3 = game.GetComponent<Unity.Transforms.Translation>()

		    if (component3 != 0)

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget_DataServer>()

		        if (component3 == 0)
                    goto INSN_18251AF04
                endif

		        [instruction error - managed method being called is null]

		        if (component3 == 0)
                    goto INSN_18251AF04
                endif

		        if (constant34 == 0)

		            INSN_18251AF04:

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget_DataServer>()

		            if (constant34 == 0)
                        goto INSN_18251AF31
                    endif

		            INSN_18251AF31:

		            Unity.Transforms.Translation component4 = .GetComponent<Unity.Transforms.Translation>()
		              = component4.

		            [instruction error - managed method being called is null]

		            if (component4 == 0)
                        goto INSN_18251AFE4
                    endif

		            System.Boolean boolean2 = game.HasBuff()

		            if (1 != 0)
                        goto INSN_18251B029
                    endif

		            System.Boolean boolean3 = game.HasBuff()

		            if (boolean3 == False)
                        goto INSN_18251AFE4
                    endif

		            if (1 != 0)

		                INSN_18251AFE4:
		                ulong local26 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (boolean3 != False)
                            goto INSN_18251B016
                        endif

		                if (constant29 <= local10)
                            goto INSN_18251B03F
                        endif

		                if (constant30 <= constant29)
                            goto INSN_18251B03F
                        endif

		                if ( != boolean3)
                            goto INSN_18251B04F
                        endif

		                INSN_18251B016:

		                INSN_18251B029:

		                INSN_18251B03F:

		                if ( != 0)

		                    INSN_18251B04F:
		                    ulong local31 = 0

		                    Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		                    if (random != 1)
		                    endif
                            
		                    ulong local34 = 0
		                    ulong local36 = 0

		                    .Dispose()

		                    if (local35 != 0)
                                goto INSN_18251B1AB
                            endif
		                    ulong local37 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (local34 == 0)
                                goto INSN_18251B12E
                            endif

		                    System.Boolean boolean4 = .TryInstantiateBuffEntityImmediate()

		                    if (boolean4 != False)
                                goto INSN_18251B13F
                            endif

		                    INSN_18251B12E:

		                    .CreateGameplayEvent()

		                    INSN_18251B13F:

		                    .SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget_DataServer>()
		                    return

		                    INSN_18251B1AB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget/Server
	System.Void .ctor()

		base..ctor()
		return


