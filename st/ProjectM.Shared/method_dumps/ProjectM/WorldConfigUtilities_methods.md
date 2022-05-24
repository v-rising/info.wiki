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
                goto INSN_180FEC55F
            endif
		endif
        
		local0[0] = typeFromHandle

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SceneSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		if (typeFromHandle2 == 0)
            goto INSN_180FEC439
        endif

		if (typeFromHandle2 == 0)
            goto INSN_180FEC57F
        endif

		INSN_180FEC439:
		local0[1] = typeFromHandle2

		if (typeFromHandle2 == 0)
            goto INSN_180FEC48C
        endif

		if (typeFromHandle2 == 0)
            goto INSN_180FEC59F
        endif

		INSN_180FEC48C:
		local0[2] = typeFromHandle2

		if (typeFromHandle2 == 0)
            goto INSN_180FEC4DF
        endif

		if (typeFromHandle2 == 0)
            goto INSN_180FEC5BF
        endif

		INSN_180FEC4DF:
		local0[3] = typeFromHandle2

		if (typeFromHandle2 == 0)
            goto INSN_180FEC532
        endif

		if (typeFromHandle2 == 0)
            goto INSN_180FEC5DF
        endif

		INSN_180FEC532:
		local0[4] = typeFromHandle2
		return local0
		throw new System.NullReferenceException()

		INSN_180FEC55F:

		INSN_180FEC57F:

		INSN_180FEC59F:

		INSN_180FEC5BF:

		INSN_180FEC5DF:


