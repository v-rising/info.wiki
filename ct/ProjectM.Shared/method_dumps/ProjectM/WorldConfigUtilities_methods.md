Type: WorldConfigUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldConfigUtilities
	static System.Void IncludeSceneSystems(ProjectM.WorldTypeConfig worldTypeConfig)

		worldTypeConfig.IncludeSystem<Unity.Scenes.SceneSystemGroup>()

		worldTypeConfig.IncludeSystem<Unity.Scenes.SceneSystem>()

		worldTypeConfig.IncludeSystem("Unity.Scenes.ResolveSceneReferenceSystem, Unity.Scenes") //(String typeStr)

		worldTypeConfig.IncludeSystem("Unity.Scenes.SceneSectionStreamingSystem, Unity.Scenes") //(String typeStr)

		worldTypeConfig.IncludeSystem("Unity.Scenes.LiveLinkResolveSceneReferenceSystem, Unity.Scenes") //(String typeStr)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldConfigUtilities
	static System.Void ExcludeSceneSystems(ProjectM.WorldTypeConfig worldTypeConfig, System.Boolean keepSceneSystemGroup)

		if (keepSceneSystemGroup == False)

		    worldTypeConfig.ExcludeSystem<Unity.Scenes.SceneSystemGroup>()
		else

		    worldTypeConfig.IncludeSystem<Unity.Scenes.SceneSystemGroup>()
		endif
        

		worldTypeConfig.ExcludeSystem<Unity.Scenes.SceneSystem>()

		worldTypeConfig.ExcludeSystem("Unity.Scenes.ResolveSceneReferenceSystem, Unity.Scenes") //(String typeStr)

		worldTypeConfig.ExcludeSystem("Unity.Scenes.SceneSectionStreamingSystem, Unity.Scenes") //(String typeStr)

		worldTypeConfig.ExcludeSystem("Unity.Scenes.LiveLinkResolveSceneReferenceSystem, Unity.Scenes") //(String typeStr)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldConfigUtilities
	static System.Type[] GetSceneSystemTypes()
		System.Type[] local0 = new System.Type[5]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SceneSystemGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		if (typeFromHandle != 0)

		    if (typeFromHandle == 0)
                goto INSN_1827E92DF
            endif
		endif
        
		local0[0] = typeFromHandle

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SceneSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		if (typeFromHandle2 == 0)
            goto INSN_1827E91B9
        endif

		if (typeFromHandle2 == 0)
            goto INSN_1827E92FF
        endif

		INSN_1827E91B9:
		local0[1] = typeFromHandle2

		if (typeFromHandle2 == 0)
            goto INSN_1827E920C
        endif

		if (typeFromHandle2 == 0)
            goto INSN_1827E931F
        endif

		INSN_1827E920C:
		local0[2] = typeFromHandle2

		if (typeFromHandle2 == 0)
            goto INSN_1827E925F
        endif

		if (typeFromHandle2 == 0)
            goto INSN_1827E933F
        endif

		INSN_1827E925F:
		local0[3] = typeFromHandle2

		if (typeFromHandle2 == 0)
            goto INSN_1827E92B2
        endif

		if (typeFromHandle2 == 0)
            goto INSN_1827E935F
        endif

		INSN_1827E92B2:
		local0[4] = typeFromHandle2
		return local0
		throw new System.NullReferenceException()

		INSN_1827E92DF:

		INSN_1827E92FF:

		INSN_1827E931F:

		INSN_1827E933F:

		INSN_1827E935F:


