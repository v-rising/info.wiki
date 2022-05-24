Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local2 = 0

		game.SetComponentImmediate<Unity.Transforms.Translation>()

		if (local2 != 0)

		    ProjectM.Network.LocalCharacter component = game.GetComponent<Stunlock.Sequencer.SequenceInstance>()

		    if (component != 0)

		        game.SetComponentImmediate<Unity.Transforms.Translation>()

		        if (component != 0)

		            game.SetComponentImmediate<Unity.Transforms.Translation>()

		            if (component != 0)

		                game.SetComponentImmediate<Unity.Transforms.Translation>()

		                if (component != 0)
		                    ulong local4 = 0

		                    if (local4 > )
		                          = .

		                        if (local4 == )

		                            if (local4 == )

		                                if (local4 == )
                                            goto INSN_180D3AF9E
                                        endif
		                            endif
                                    

		                            System.Boolean boolean = game.HasBuff()

		                            if (boolean == False)
                                        goto INSN_180D3ACF5
                                    endif

		                            Unity.Transforms.Translation component2 = game.GetComponent<Stunlock.Sequencer.SequenceInstance>(local2) //(Entity entity)

		                            if (component2 == 0)
                                        goto INSN_180D3AD39
                                    endif

		                            Stunlock.Sequencer.SequenceInstance component3 = game.GetComponent<Stunlock.Sequencer.SequenceInstance>()

		                            game.SetComponentImmediate<Stunlock.Sequencer.SequenceInstance>()

		                            game.SetComponentImmediate<Unity.Transforms.Translation>()

		                            INSN_180D3ACF5:
		                            ulong local11 = 0

		                            game.PlaySequence()

		                            INSN_180D3AD39:

		                            Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		                              = fixedString64.

		                            ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()

		                            Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		                              = fixedString642.

		                            ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Mathematics.float3>()

		                            Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		                              = fixedString643.

		                            ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()

		                            Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		                              = fixedString644.

		                            ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		                        else
		                            ulong local34 = 0
		                        endif
                                

		                        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit_Client>()
		                    endif
                            
		                    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit/Client
	System.Void .ctor()
		ulong local1 = 0

		base..ctor(local1) //(Int32 lcid)
		return


