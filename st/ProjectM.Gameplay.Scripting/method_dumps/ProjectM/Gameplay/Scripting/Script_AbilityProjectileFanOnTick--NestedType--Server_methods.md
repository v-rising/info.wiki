Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityProjectileFanOnTick/Server
	static System.Void OnTick(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		System.UInt32 local7 = random.state

		game.SetComponentImmediate<Unity.Transforms.Rotation>()

		if (random != 0)

		    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		    if (random != 0)

		        game.SetComponentImmediate<Unity.Transforms.Rotation>()

		        if (random != 0)

		            game.SetComponentImmediate<Unity.Transforms.Rotation>()

		            if (random != 0)

		                System.Boolean boolean = game.TryGetAimDirectionPlane()
		                ulong local10 = 0

		                if (boolean == False)
		                else
		                endif
                        

		                Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		                Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.AxisAngle()
		                System.Single local21 = local3 * 0.5

		                Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.AxisAngle()

		                Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.math.mul()
		                local3 += 1

		                game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityProjectileFanOnTick_DataServer>()

		                if (local3 <= 0)
                            goto INSN_180D487B9
                        endif
		                ulong local28 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (local3 == 0)
                            goto INSN_180D48643
                        endif

		                if (local3 >= 0)
                            goto INSN_180D48636
                        endif
		                local3 += 1

		                INSN_180D48636:

		                if (local3 != 0)
                            goto INSN_180D48643
                        endif

		                INSN_180D48643:

		                Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		                game.AddComponentData<ProjectM.Shared.SpellGroup>(entity, local3) //(Entity entity, T componentData)

		                game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityProjectileFanOnTick_DataServer>(entity, local3) //(Entity entity, T component)

		                if (entity == 0)
                            goto INSN_180D48780
                        endif

		                if (local3 <= local10)
                            goto INSN_180D48761
                        endif

		                Unity.Mathematics.quaternion quaternion5 = Unity.Mathematics.quaternion.AxisAngle()

		                Unity.Mathematics.quaternion quaternion6 = Unity.Mathematics.math.mul()

		                INSN_180D48761:

		                game.SetComponentImmediate<Unity.Transforms.Rotation>(entity, local3) //(Entity entity, T component)

		                INSN_180D48780:

		                Unity.Mathematics.quaternion quaternion7 = Unity.Mathematics.math.mul()
		                local4 += 1

		                INSN_180D487B9:
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityProjectileFanOnTick/Server
	System.Void .ctor()

		base..ctor()
		return


