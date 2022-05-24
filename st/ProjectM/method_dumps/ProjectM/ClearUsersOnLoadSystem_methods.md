Type: ClearUsersOnLoadSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ClearUsersOnLoadSystem
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local2[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local2[1] = componentType2
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1849BACFC
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._UserQuery = constant25

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()

		INSN_1849BACFC:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClearUsersOnLoadSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		while (local2 < )

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.ServerBootstrapSystem.ClearUserNetworkState()
		    local2 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local9 != 0)
            goto INSN_1849BADE3
        endif
		return

		INSN_1849BADE3:



	Generated Pseudocode:

	Declaring Type: ProjectM.ClearUsersOnLoadSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClearUsersOnLoadSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


