Type: BootstrapUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.BootstrapUtility
	static System.Void GetSubsceneLoadInfo(Unity.Scenes.SceneSystem sceneSystem, System.Int32& numOfLoaded, System.Int32& numOfRequested)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = sceneSystem.EntityManager
		System.Int32 2 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SceneReference>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.RequestSceneLoaded>()
		local7[1] = componentType2

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Collections.NativeArray`1<Unity.Entities.RequestSceneLoaded> nativeArray2 = .ToComponentDataArray<Unity.Entities.RequestSceneLoaded>()

		if (local4 < )

		    if ("{il2cpp array field local17->}" != 1)
		        local4 += 1

		        System.Boolean isSceneLoaded = sceneSystem.IsSceneLoaded()

		        if (isSceneLoaded != False)
		            local4 += 1
		        endif
                
		        local4 += 1
		    endwhile
            
		    goto INSN_181DF8EEC
            
		else
		    numOfLoaded.m_value = local4
		    numOfRequested.m_value = local4
		    local4 += 1
		endif
        
		throw new System.MissingMethodException()

		if (local4 != 0)
            goto INSN_181DF8FDD
        endif

		if (local4 == 0)
            goto INSN_181DF8F45
        endif
		System.Int32 -1 = 4294967295

		if ( != 183)
            goto INSN_181DF8F45
        endif

		INSN_181DF8F45:
		throw new System.MissingMethodException()

		if (constant39 != 0)
            goto INSN_181DF8FE8
        endif

		if (local4 == 0)
            goto INSN_181DF8F82
        endif
		System.Int32 -1 = 4294967295

		if ( != 183)
            goto INSN_181DF8F82
        endif

		INSN_181DF8F82:

		.Dispose()

		if (constant46 != 0)
            goto INSN_181DF8FF3
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_181DF8FDD:

		INSN_181DF8FE8:

		INSN_181DF8FF3:



	Generated Pseudocode:

	Declaring Type: ProjectM.BootstrapUtility
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BootstrapUtility
	static System.Void .cctor()
		ulong local0 = 0

		System.String tempPath = System.IO.Path.GetTempPath()

		System.String string = System.IO.Path.Combine(tempPath, "VRisingServerStarted") //(String path1, String path2)
		. = string


