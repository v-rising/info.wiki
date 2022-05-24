Type: TileModelQueryDesc


	Generated Pseudocode:

	Declaring Type: ProjectM.TileModelQueryDesc
	static Unity.Entities.EntityQueryDesc QueryEnabledTileModels(Unity.Entities.ComponentType[] componentTypes)
		System.Int32 length = componentTypes.Length
		length += 4
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[length]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.Exclude<ProjectM.DisabledWaitingForTransform>()
		local2[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.Tiles.DisabledTileModel>()
		local2[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<ProjectM.Network.DisabledDueToTimeout>()
		local2[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.Exclude<Unity.Entities.DestroyTag>()
		local2[3] = componentType4
		System.Int64 local7 = 4
		System.Int32 length2 = componentTypes.Length
		ulong local10 = 0

		System.Array.Copy(componentTypes, local10, local2, local7, length2) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(2, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)
		return entityQueryDesc
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TileModelQueryDesc
	static Unity.Entities.EntityQueryDesc[] QueryDisabledTileModels(Unity.Entities.ComponentType[] componentTypes)
		System.Int32 length = componentTypes.Length
		length += 1
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[length]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisabledWaitingForTransform>()
		ulong local4 = 0
		local2[0] = componentType
		System.Int32 length2 = componentTypes.Length
		ulong local6 = 0
		System.Int32 1 = 1

		System.Array.Copy(componentTypes, local6, local2, 1, length2) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(2, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)
		System.Int32 length3 = componentTypes.Length
		length3 += 1
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[length3]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.DisabledTileModel>()
		local10[0] = componentType2
		System.Int32 1 = 1
		System.Int32 length4 = componentTypes.Length
		ulong local13 = 0

		System.Array.Copy(componentTypes, local13, local10, 1, length4) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc(2, local10) //(EntityQueryOptions options, ComponentType[] componentTypes)
		System.Int32 length5 = componentTypes.Length
		length5 += 1
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[length5]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DisabledDueToTimeout>()
		local17[0] = componentType3
		System.Int32 1 = 1
		System.Int32 length6 = componentTypes.Length
		ulong local20 = 0

		System.Array.Copy(componentTypes, local20, local17, 1, length6) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc3 = SystemUtilities.CreateEntityQueryDesc(2, local17) //(EntityQueryOptions options, ComponentType[] componentTypes)
		System.Int32 length7 = componentTypes.Length
		length7 += 1
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[length7]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local24[0] = componentType4
		System.Int32 1 = 1
		System.Int32 length8 = componentTypes.Length
		ulong local27 = 0

		System.Array.Copy(componentTypes, local27, local24, 1, length8) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc4 = SystemUtilities.CreateEntityQueryDesc(2, local24) //(EntityQueryOptions options, ComponentType[] componentTypes)
		System.Int32 4 = 4
		Unity.Entities.EntityQueryDesc[] local30 = new Unity.Entities.EntityQueryDesc[0]

		if (entityQueryDesc != 0)

		    if (local30 == 0)
                goto INSN_180FD9B3A
            endif
		endif
        
		local30[0] = entityQueryDesc

		if (entityQueryDesc2 == 0)
            goto INSN_180FD9A4D
        endif

		if (local30 == 0)
            goto INSN_180FD9B5A
        endif

		INSN_180FD9A4D:
		local30[1] = entityQueryDesc2

		if (entityQueryDesc3 == 0)
            goto INSN_180FD9A83
        endif

		if (local30 == 0)
            goto INSN_180FD9B7A
        endif

		INSN_180FD9A83:
		local30[2] = entityQueryDesc3

		if (entityQueryDesc4 == 0)
            goto INSN_180FD9AB9
        endif

		if (local30 == 0)
            goto INSN_180FD9B9A
        endif

		INSN_180FD9AB9:
		local30[3] = entityQueryDesc4
		return local30
		throw new System.NullReferenceException()


