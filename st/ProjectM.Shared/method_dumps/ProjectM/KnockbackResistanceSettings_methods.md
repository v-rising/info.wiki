Type: KnockbackResistanceSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.KnockbackResistanceSettings
	System.Boolean TryGetKnockbackResistance(ProjectM.KnockbackResistanceCategory knockbackResistanceCategory, System.Int32& knockbackResistanceIndex)
		System.Collections.Generic.List`1<ProjectM.KnockbackResistanceSettings/KnockbackEntry> knockbackEntries = this.KnockbackEntries
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 32 = 32

		while (local5 < )
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = knockbackEntries._items

		    [instruction error - managed method being called is null]

		    if (_items == 0)
		        System.Collections.Generic.List`1<ProjectM.KnockbackResistanceSettings/KnockbackEntry> knockbackEntries2 = this.KnockbackEntries
		        local4 += 1
		         += 16
		        local5 = local4
		    endwhile
            
		    goto INSN_180DA7B51
            
		    knockbackResistanceIndex.m_value = local4
		    System.Int64 local10 = 1
		    return local10

		    INSN_180DA7B51:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.KnockbackResistanceSettings
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.KnockbackResistanceSettings/KnockbackEntry> list = new System.Collections.Generic.List`1<ProjectM.KnockbackResistanceSettings/KnockbackEntry>()

		list..ctor()
		this.KnockbackEntries = list

		base..ctor()
		return


