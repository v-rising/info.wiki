Type: StunDragData


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Void SetData(UnityEngine.Sprite viewIcon, System.String type, System.Object data)
		ProjectM.UI.StunDragData.<Icon>k__BackingField = viewIcon
		 += 16
		ProjectM.UI.StunDragData.<Icon>k__BackingField = type
		 += 24
		ProjectM.UI.StunDragData.<Icon>k__BackingField = data
		. = 1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Boolean TryGetIcon(UnityEngine.Sprite& icon)
		UnityEngine.Sprite Icon = ProjectM.UI.StunDragData.<Icon>k__BackingField
		icon. = Icon
		ulong local2 = 0
		return local2
		UnityEngine.Sprite Icon2 = ProjectM.UI.StunDragData.<Icon>k__BackingField
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(Icon2, local5) //(Object x, Object y)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Boolean TryGetData(System.Object& data, System.String type)
		System.Object Data = ProjectM.UI.StunDragData.<Data>k__BackingField
		data. = Data
		ulong local3 = 0
		return local3

		if (constant13 == 0)
		    return True
		endif
        
		System.String Type = ProjectM.UI.StunDragData.<Type>k__BackingField

		[instruction error - managed method being called is null]
		return constant21



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Boolean TryGetData(T& data, System.String type)
		System.Object Data = ProjectM.UI.StunDragData.<Data>k__BackingField

		if ( == 1)
		endif
        

		if (StunDragData != 0)
            goto INSN_181D886F7
        endif
		data. = StunDragData
		return StunDragData

		INSN_181D886F7:

		if ( != StunDragData)
            goto INSN_181D887BE
        endif

		if (type != 0)
            goto INSN_181D8877A
        endif

		INSN_181D8877A:
		System.String Type = ProjectM.UI.StunDragData.<Type>k__BackingField

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()

		INSN_181D887BE:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Boolean TryGetDataAndType(T& data, System.String& type)
		System.String Type = ProjectM.UI.StunDragData.<Type>k__BackingField
		type. = Type
		System.Object Data = ProjectM.UI.StunDragData.<Data>k__BackingField

		if ( == 1)
		endif
        

		if (StunDragData != 0)
            goto INSN_181D885D4
        endif
		data. = StunDragData
		return StunDragData

		INSN_181D885D4:

		if (Data != 0)
            goto INSN_181D885F5
        endif
		ulong local4 = 0

		INSN_181D885F5:

		if (local4 == 0)
            goto INSN_181D88646
        endif
		System.Boolean HasData = ProjectM.UI.StunDragData.<HasData>k__BackingField

		INSN_181D88646:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Void ClearData()
		System.String empty = System.String.Empty
		 += 16
		ProjectM.UI.StunDragData.<Icon>k__BackingField = empty
		 += 24
		. = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static UnityEngine.Sprite get_Icon()
		UnityEngine.Sprite Icon = ProjectM.UI.StunDragData.<Icon>k__BackingField
		return Icon



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Void set_Icon(UnityEngine.Sprite value)
		ProjectM.UI.StunDragData.<Icon>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Boolean get_HasData()
		System.Boolean HasData = ProjectM.UI.StunDragData.<HasData>k__BackingField
		return HasData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Void set_HasData(System.Boolean value)
		ProjectM.UI.StunDragData.<HasData>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.String get_Type()

		if (constant1 == 0)
		endif
        
		System.String Type = ProjectM.UI.StunDragData.<Type>k__BackingField
		return Type



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Void set_Type(System.String value)
		 += 16
		ProjectM.UI.StunDragData.<Icon>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Object get_Data()
		System.Object Data = ProjectM.UI.StunDragData.<Data>k__BackingField
		return Data



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Void set_Data(System.Object value)
		 += 24
		ProjectM.UI.StunDragData.<Icon>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Boolean get_IconConsumed()
		System.Boolean IconConsumed = ProjectM.UI.StunDragData.<IconConsumed>k__BackingField
		return IconConsumed



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Void set_IconConsumed(System.Boolean value)
		ProjectM.UI.StunDragData.<IconConsumed>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Void CreateAndSetInventoryDrag(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ItemGridSelectionEntry entry)

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(target) //(Entity entity)
		ProjectM.PrefabGUID entryId = entry.EntryId
		ulong local5 = 0

		[instruction error - managed method being called is null]
		System.Int32 local7 = entryId.GuidHash

		[instruction error - managed method being called is null]

		if ("InventoryDrag" == 0)
		    UnityEngine.UI.Image itemIcon = entry.ItemIcon
		    UnityEngine.Sprite m_Sprite = itemIcon.m_Sprite
		    ProjectM.PrefabGUID entryId2 = entry.EntryId
		    System.Int32 entryIndex = entry.EntryIndex
		    ProjectM.UI.StunDragData.<Icon>k__BackingField = m_Sprite
		     += 16
		    ProjectM.UI.StunDragData.<Icon>k__BackingField = "InventoryDrag"
		     += 24
		    ProjectM.UI.StunDragData.<Icon>k__BackingField = entryIndex
		    . = 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Void CreateAndSetInventoryDrag(Unity.Entities.EntityManager entityManager, ProjectM.Network.NetworkId fromInventory, ItemGridSelectionEntry entry)
		ulong local3 = 0
		ProjectM.PrefabGUID entryId = entry.EntryId

		[instruction error - managed method being called is null]
		System.Int32 local6 = entryId.GuidHash

		[instruction error - managed method being called is null]

		if ("InventoryDrag" == 0)
		    UnityEngine.UI.Image itemIcon = entry.ItemIcon
		    UnityEngine.Sprite m_Sprite = itemIcon.m_Sprite
		    ProjectM.PrefabGUID entryId2 = entry.EntryId
		    System.Int32 entryIndex = entry.EntryIndex
		    ProjectM.UI.StunDragData.<Icon>k__BackingField = m_Sprite
		     += 16
		    ProjectM.UI.StunDragData.<Icon>k__BackingField = "InventoryDrag"
		     += 24
		    ProjectM.UI.StunDragData.<Icon>k__BackingField = entryIndex
		    . = 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Void ConsumeIcon()
		. = 1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StunDragData
	static System.Void ResetConsumeIcon()
		. = 0
		return


