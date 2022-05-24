Type: DrawTileGridJob`1


	Generated Pseudocode:

	Declaring Type: ProjectM.DrawTileGridJob`1
	static Unity.Entities.ComponentType[] GetRequiredComponentTypes()
		Unity.Entities.ComponentType[] local0 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly()
		local0[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local0[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DrawGrid>()
		local0[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DrawGridBuffer>()
		local0[3] = componentType4
		return local0
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DrawTileGridJob`1
	static ProjectM.DrawTileGridJob`1<TShowGridComponent> CreateJobData(Unity.Entities.SystemBase system)

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_18500E28D
        endif

		INSN_18500E28D:

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.DrawGrid> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.DrawGrid>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.DrawGridBuffer> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.DrawGridBuffer>()
		system. = 0
		system.m_StatePtr = local3
		system. = local6
		system. = constant24
		return system
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DrawTileGridJob`1
	ProjectM.DrawTileGridJob`1/Chunk<TShowGridComponent> GetChunk(Unity.Entities.ArchetypeChunk chunk)

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_1832BC156
        endif

		INSN_1832BC156:
		this.ShowGridDataType = constant1


