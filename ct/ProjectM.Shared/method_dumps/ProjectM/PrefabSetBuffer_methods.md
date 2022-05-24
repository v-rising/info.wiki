Type: PrefabSetBuffer


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabSetBuffer
	static System.Boolean Contains(Unity.Entities.DynamicBuffer`1<ProjectM.PrefabSetBuffer>& prefabSetBuffer, ProjectM.PrefabGUID prefabGuid)
		System.Int32 local2 = prefabGuid.GuidHash
		ulong local3 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.PrefabSetBuffer item = .Item
		    ProjectM.PrefabGUID local9 = item.PrefabGUID

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_182BCAF3C
            endif
		    local3 += 1

		    System.Int32 length2 = .Length
		endif
        
		ulong local12 = 0
		return local12

		INSN_182BCAF3C:
		return True


