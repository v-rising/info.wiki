Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn/Client
	static System.Void Spawn(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local3 = 0

		System.Boolean boolean = game.TryGetBuffer<ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn_Buffer>()

		if (boolean != False)

		    System.Boolean boolean2 = game.TryGetBuffer<ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn_Buffer>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = game.TryGetBuffer<ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn_Buffer>()

		        if (boolean3 != False)

		            System.Boolean boolean4 = game.TryGetBuffer<ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn_Buffer>()

		            if (boolean4 != False)

		                System.Boolean boolean5 = game.TryGetBuffer<ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn_Buffer>()

		                if (boolean5 != False)

		                    System.Int32 length = game.Length

		                    if (length > 0)

		                        T item = game.Item
		                        local3 += 1

		                        System.Int32 length2 = game.Length
		                    endif
                            
		                    length += 62
		                    System.Int64 local12 = length * 0x27D4EB2D
		                    System.Int64 local13 = local12 * local3

		                    System.Int32 length3 = local12.Length

		                    if (length3 <= 0)
                                goto INSN_181CE0415
                            endif

		                    T item2 = local12.Item

		                    if (local13 <= )
                                goto INSN_181CE0415
                            endif
		                    local3 += 1

		                    System.Int32 length4 = local12.Length
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn/Client
	System.Void .ctor()

		base..ctor()
		return


