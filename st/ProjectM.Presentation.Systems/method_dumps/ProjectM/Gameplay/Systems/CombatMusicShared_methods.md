Type: CombatMusicShared


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.CombatMusicShared
	static System.Boolean TryGetIndexOfElement(Unity.Entities.Entity target, Unity.Entities.DynamicBuffer`1<ProjectM.CombatMusicListener_SourceElement> sourceBuffer, System.Int32& result)
		ulong local3 = 0

		System.Int32 length = sourceBuffer.Length

		if (length > 0)

		    T item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_18140C609
            endif
		    local3 += 1

		    System.Int32 length2 = sourceBuffer.Length
		endif
        
		ulong local8 = 0
		return local8

		INSN_18140C609:
		result.m_value = 0


