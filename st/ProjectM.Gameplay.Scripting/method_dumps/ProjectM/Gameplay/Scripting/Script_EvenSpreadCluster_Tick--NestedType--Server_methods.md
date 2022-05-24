Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster_Tick/Server
	static System.Void OnTick(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)
		ulong local3 = 0

		System.Boolean boolean = game.TryGetComponent<ProjectM.Gameplay.Scripting.EvenSpreadCluster_Tick_DataServer>()

		if (boolean != False)

		    ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster_Tick/Server.SpawnCluster(game, self, local3) //(ServerGameManager& game, SelfServer& self, EvenSpreadCluster_Tick_DataServer& dataServer)

		    game.SetComponentDeferred<ProjectM.Gameplay.Scripting.EvenSpreadCluster_Tick_DataServer>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster_Tick/Server
	static System.Void SpawnCluster(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.Gameplay.Scripting.EvenSpreadCluster_Tick_DataServer& dataServer)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		System.UInt32 local7 = random.state
		ulong local8 = 0

		if (dataServer.UseAimDirection != local8)

		    game.SetComponentImmediate<Unity.Transforms.Translation>()

		    if (local8 == 0)
                goto INSN_181905776
            endif

		    if (dataServer.UseAimDirection != local4)

		        game.SetComponentImmediate<Unity.Transforms.Translation>()

		        if (local8 == 0)
                    goto INSN_181905776
                endif

		        if (dataServer.UseAimDirection != local4)

		            game.SetComponentImmediate<Unity.Transforms.Translation>()

		            if (local8 == 0)
                        goto INSN_181905776
                    endif
		        endif
                

		        game.SetComponentImmediate<Unity.Transforms.Translation>()

		        if (local8 != 0)
                    goto INSN_1819050F1
                endif

		        game.SetComponentImmediate<Unity.Transforms.Translation>()

		        if (local8 != 0)
                    goto INSN_181905102
                endif

		        INSN_1819050F1:

		        game.SetComponentImmediate<Unity.Transforms.Translation>()

		        if (local8 == 0)
                    goto INSN_181905776
                endif

		        INSN_181905102:

		        if (dataServer.UseAIReturnPosAsOrigo == local4)
                    goto INSN_18190518E
                endif

		        game.SetComponentImmediate<Unity.Transforms.Translation>()

		        if (local3 == 0)
                    goto INSN_18190518E
                endif

		        INSN_18190518E:

		        if (dataServer.UseAimDirection == local4)
                    goto INSN_1819051D9
                endif

		        System.Boolean boolean = game.TryGetAimDirectionPlane()

		        if (boolean == False)
                    goto INSN_1819051D9
                endif

		        INSN_1819051D9:

		        Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		        Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.AxisAngle()

		        Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.AxisAngle()
		        System.Single randomAngle = dataServer.RandomAngle
		        System.Single local25 =  * dataServer.RotationPerTick

		        if (dataServer.IndividualRandom != local4)
                    goto INSN_181905365
                endif

		        INSN_181905365:
		        System.Single local27 = randomAngle * -0.5

		        Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.quaternion.AxisAngle()

		        Unity.Mathematics.quaternion quaternion5 = Unity.Mathematics.math.mul()

		        if (constant64 <= local4)
                    goto INSN_181905731
                endif

		        while (dataServer.IndividualRandom != False)

		            Unity.Mathematics.quaternion quaternion6 = Unity.Mathematics.quaternion.AxisAngle()

		            Unity.Mathematics.quaternion quaternion7 = Unity.Mathematics.math.mul()

		            [instruction error - managed method being called is null]
		              = quaternion7.

		            Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Throw_Prefabs_To_Spawn> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.Throw_Prefabs_To_Spawn>()

		            System.Int32 length = .Length
		            length = local41

		            ProjectM.Gameplay.Scripting.Throw_Prefabs_To_Spawn item = length.Item
		            ProjectM.PrefabGUID local45 = item.Value

		            Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		            game.SetComponentImmediate<Unity.Transforms.Translation>()

		            if (entity != 0)

		                if (dataServer.AlwaysMaxRange != False)
		                endif
                        

		                game.SetComponentImmediate<ProjectM.TargetAoE>()

		                game.SetComponentImmediate<Unity.Transforms.Translation>()
		            endif
                    

		            Unity.Mathematics.quaternion quaternion8 = Unity.Mathematics.math.mul()
		            local4 += 1
		        endwhile
                
		        goto INSN_1819054F9
                

		        INSN_181905731:

		        INSN_181905776:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster_Tick/Server
	System.Void .ctor()

		base..ctor()
		return


