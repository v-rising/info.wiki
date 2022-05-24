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
                    goto INSN_180D4A594
                endif

		        [instruction error - managed method being called is null]

		        if (component3 == 0)
                    goto INSN_180D4A594
                endif

		        if (constant34 == 0)

		            INSN_180D4A594:

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget_DataServer>()

		            if (constant34 == 0)
                        goto INSN_180D4A5C1
                    endif

		            INSN_180D4A5C1:

		            Unity.Transforms.Translation component4 = .GetComponent<Unity.Transforms.Translation>()
		              = component4.

		            [instruction error - managed method being called is null]

		            if (component4 == 0)
                        goto INSN_180D4A674
                    endif

		            System.Boolean boolean2 = game.HasBuff()

		            if (1 != 0)
                        goto INSN_180D4A6B9
                    endif

		            System.Boolean boolean3 = game.HasBuff()

		            if (boolean3 == False)
                        goto INSN_180D4A674
                    endif

		            if (1 != 0)

		                INSN_180D4A674:
		                ulong local26 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (boolean3 != False)
                            goto INSN_180D4A6A6
                        endif

		                if (constant29 <= local10)
                            goto INSN_180D4A6CF
                        endif

		                if (constant30 <= constant29)
                            goto INSN_180D4A6CF
                        endif

		                if ( != boolean3)
                            goto INSN_180D4A6DF
                        endif

		                INSN_180D4A6A6:

		                INSN_180D4A6B9:

		                INSN_180D4A6CF:

		                if ( != 0)

		                    INSN_180D4A6DF:
		                    ulong local31 = 0

		                    Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		                    if (random != 1)
		                    endif
                            
		                    ulong local34 = 0
		                    ulong local36 = 0

		                    .Dispose()

		                    if (local35 != 0)
                                goto INSN_180D4A83B
                            endif
		                    ulong local37 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (local34 == 0)
                                goto INSN_180D4A7BE
                            endif

		                    System.Boolean boolean4 = .TryInstantiateBuffEntityImmediate()

		                    if (boolean4 != False)
                                goto INSN_180D4A7CF
                            endif

		                    INSN_180D4A7BE:

		                    .CreateGameplayEvent()

		                    INSN_180D4A7CF:

		                    .SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget_DataServer>()
		                    return

		                    INSN_180D4A83B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget/Server
	System.Void .ctor()

		base..ctor()
		return


