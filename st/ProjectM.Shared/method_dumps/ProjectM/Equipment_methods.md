Type: Equipment


	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	System.Boolean IsEquipped(Unity.Entities.Entity itemEntity)

		System.Boolean isEquipped = this.IsEquipped()
		return isEquipped



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	System.Void SetEquipped(ProjectM.EquipmentType equipmentType, Unity.Entities.Entity itemEntity, ProjectM.PrefabGUID itemId)
		System.Int32 local4 = itemId.GuidHash
		System.Int32 local5 = equipmentType.value__

		if (local5 <= 9)
		     += constant5

		    [instruction error - managed method being called is null]
		    this. = 0
		    this.ArmorHeadgearSlotId = local4

		    [instruction error - managed method being called is null]
		    this.ArmorChestSlotEntity._Entity.Version = NetworkedEntity
		    this.ArmorChestSlotId = local4

		    [instruction error - managed method being called is null]
		    this.WeaponSlotEntity._Entity.Version = NetworkedEntity
		    this.WeaponSlotId = local4

		    [instruction error - managed method being called is null]
		    this.GrimoireSlotEntity._Entity.Version = NetworkedEntity
		    this.GrimoireSlotId = local4

		    [instruction error - managed method being called is null]
		    this.ArmorFootgearSlotEntity._Entity.Version = NetworkedEntity
		    this.ArmorFootgearSlotId = local4

		    [instruction error - managed method being called is null]
		    this.ArmorLegsSlotEntity._Entity.Version = NetworkedEntity
		    this.ArmorLegsSlotId = local4

		    [instruction error - managed method being called is null]
		    this.ClothLegsSlotEntity._Entity.Version = NetworkedEntity
		    this.ClothLegsSlotId = local4

		    [instruction error - managed method being called is null]
		    this.ClothChestSlotEntity._Entity.Version = NetworkedEntity
		    this.ClothChestSlotId = local4

		    [instruction error - managed method being called is null]
		    this.CloakSlotEntity._Entity.Version = NetworkedEntity
		    this.CloakSlotId = local4

		    [instruction error - managed method being called is null]
		    this.ArmorGlovesSlotEntity._Entity.Version = NetworkedEntity
		    this.ArmorGlovesSlotId = local4
		endif
        
		return
		 += constant66



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	System.Boolean IsEquipped(Unity.Entities.Entity itemEntity, ProjectM.EquipmentType& equipmentType)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)

		    Unity.Entities.Entity syncedEntityOrNull = this.GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull != 0)
		    endif
            

		    Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull2 == 0)
                goto INSN_182008171
            endif

		    INSN_182008171:

		    Unity.Entities.Entity syncedEntityOrNull3 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull3 == 0)
                goto INSN_182008194
            endif

		    INSN_182008194:

		    Unity.Entities.Entity syncedEntityOrNull4 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull4 == 0)
                goto INSN_1820081B7
            endif

		    INSN_1820081B7:

		    Unity.Entities.Entity syncedEntityOrNull5 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull5 == 0)
                goto INSN_1820081DA
            endif

		    INSN_1820081DA:

		    Unity.Entities.Entity syncedEntityOrNull6 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull6 == 0)
                goto INSN_1820081FD
            endif

		    INSN_1820081FD:

		    Unity.Entities.Entity syncedEntityOrNull7 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull7 == 0)
                goto INSN_182008220
            endif

		    INSN_182008220:

		    Unity.Entities.Entity syncedEntityOrNull8 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull8 == 0)
                goto INSN_182008243
            endif

		    INSN_182008243:

		    Unity.Entities.Entity syncedEntityOrNull9 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull9 == 0)
                goto INSN_182008269
            endif

		    INSN_182008269:

		    Unity.Entities.Entity syncedEntityOrNull10 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull10 == 0)
                goto INSN_18200828F
            endif

		    INSN_18200828F:
		    System.Boolean local35 = constant21 != 10
		    return local35
		endif
        
		ulong local36 = 0
		return local36



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	System.Boolean IsEquipped(ProjectM.PrefabGUID itemType, ProjectM.EquipmentType& equipmentType)
		ulong local3 = 0
		System.Int32 local4 = itemType.GuidHash

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)
		    ProjectM.PrefabGUID armorHeadgearSlotId = this.ArmorHeadgearSlotId

		    [instruction error - managed method being called is null]

		    if ( != 0)
		    endif
            
		    ProjectM.PrefabGUID armorChestSlotId = this.ArmorChestSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182007F97
            endif

		    INSN_182007F97:
		    ProjectM.PrefabGUID weaponSlotId = this.WeaponSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182007FAE
            endif

		    INSN_182007FAE:
		    ProjectM.PrefabGUID grimoireSlotId = this.GrimoireSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182007FC5
            endif

		    INSN_182007FC5:
		    ProjectM.PrefabGUID armorFootgearSlotId = this.ArmorFootgearSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182007FDC
            endif

		    INSN_182007FDC:
		    ProjectM.PrefabGUID armorLegsSlotId = this.ArmorLegsSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182007FF3
            endif

		    INSN_182007FF3:
		    ProjectM.PrefabGUID clothChestSlotId = this.ClothChestSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_18200800A
            endif

		    INSN_18200800A:
		    ProjectM.PrefabGUID clothLegsSlotId = this.ClothLegsSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182008021
            endif

		    INSN_182008021:
		    ProjectM.PrefabGUID cloakSlotId = this.CloakSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_18200803B
            endif

		    INSN_18200803B:
		    ProjectM.PrefabGUID armorGlovesSlotId = this.ArmorGlovesSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182008055
            endif

		    INSN_182008055:
		    System.Boolean local26 = constant12 != 10
		    return local26
		endif
        
		ulong local27 = 0
		return local27



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	System.Boolean IsEquipped(ProjectM.EquipmentType equipmentType)
		System.Int32 local2 = equipmentType.value__

		ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()
		ulong local5 = 0
		System.Int32 version = equipmentEntity._Entity.Version

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		return version



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	ProjectM.NetworkedEntity GetEquipmentEntity(ProjectM.EquipmentType equipmentType)

		if (il2cppMethodInfo <= 9)
		     += constant5
		      = equipmentType.
		      = equipmentType.
		      = equipmentType.
		      = equipmentType.
		      = equipmentType.
		      = equipmentType.
		      = equipmentType.
		      = equipmentType.
		      = equipmentType.
		      = equipmentType.
		else
		    ulong local2 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		endif
        
		this. = NetworkedEntity
		return this
		System.Int64 local4 =  * 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	static System.Boolean IsValidEquipmentType(ProjectM.EquipmentType equipmentType)

		if (equipmentType > 5)

		    if ( > 1)
		        ulong local1 = 0
		        return local1
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	ProjectM.PrefabGUID GetEquipmentItemId(ProjectM.EquipmentType equipmentType)

		if (equipmentType <= 9)
		    System.Int32 local2 = equipmentType.value__
		    equipmentType += constant2
		    ProjectM.PrefabGUID armorHeadgearSlotId = this.ArmorHeadgearSlotId
		    return armorHeadgearSlotId
		    ProjectM.PrefabGUID armorChestSlotId = this.ArmorChestSlotId
		    return armorChestSlotId
		    ProjectM.PrefabGUID weaponSlotId = this.WeaponSlotId
		    return weaponSlotId
		    ProjectM.PrefabGUID grimoireSlotId = this.GrimoireSlotId
		    return grimoireSlotId
		    ProjectM.PrefabGUID armorFootgearSlotId = this.ArmorFootgearSlotId
		    return armorFootgearSlotId
		    ProjectM.PrefabGUID armorLegsSlotId = this.ArmorLegsSlotId
		    return armorLegsSlotId
		    ProjectM.PrefabGUID clothLegsSlotId = this.ClothLegsSlotId
		    return clothLegsSlotId
		    ProjectM.PrefabGUID clothChestSlotId = this.ClothChestSlotId
		    return clothChestSlotId
		    ProjectM.PrefabGUID cloakSlotId = this.CloakSlotId
		    return cloakSlotId
		    ProjectM.PrefabGUID armorGlovesSlotId = this.ArmorGlovesSlotId
		    return armorGlovesSlotId
		endif
        
		ulong local13 = 0

		[instruction error - managed method being called is null]
		return 

		if ( <= )
            goto INSN_182007E7B
        endif

		INSN_182007E7B:

		if ( <= )
            goto INSN_182007E87
        endif

		INSN_182007E87:



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	System.Void GetAllEquipmentEntities(Unity.Collections.NativeList`1<Unity.Entities.Entity> equipment)

		Unity.Entities.Entity syncedEntityOrNull = this.GetSyncedEntityOrNull()
		ulong local4 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull, syncedEntityOrNull) //(Entity lhs, Entity rhs)

		if (boolean != False)

		    syncedEntityOrNull.Add()
		endif
        

		Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()
		ulong local9 = 0

		System.Int64 workingSet = System.Environment.WorkingSet

		[instruction error - managed method being called is null]

		if (workingSet == constant12)
            goto INSN_182007975
        endif

		syncedEntityOrNull2.Add()

		INSN_182007975:

		Unity.Entities.Entity syncedEntityOrNull3 = .GetSyncedEntityOrNull()
		ulong local14 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean2 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull3, syncedEntityOrNull3) //(Entity lhs, Entity rhs)

		if (boolean2 == False)
            goto INSN_1820079DB
        endif

		syncedEntityOrNull3.Add()

		INSN_1820079DB:

		Unity.Entities.Entity syncedEntityOrNull4 = .GetSyncedEntityOrNull()
		ulong local19 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean3 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull4, syncedEntityOrNull4) //(Entity lhs, Entity rhs)

		if (boolean3 == False)
            goto INSN_182007A41
        endif

		syncedEntityOrNull4.Add()

		INSN_182007A41:

		Unity.Entities.Entity syncedEntityOrNull5 = .GetSyncedEntityOrNull()
		ulong local24 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean4 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull5, syncedEntityOrNull5) //(Entity lhs, Entity rhs)

		if (boolean4 == False)
            goto INSN_182007AA7
        endif

		syncedEntityOrNull5.Add()

		INSN_182007AA7:

		Unity.Entities.Entity syncedEntityOrNull6 = .GetSyncedEntityOrNull()
		ulong local29 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean5 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull6, syncedEntityOrNull6) //(Entity lhs, Entity rhs)

		if (boolean5 == False)
            goto INSN_182007B0D
        endif

		syncedEntityOrNull6.Add()

		INSN_182007B0D:

		Unity.Entities.Entity syncedEntityOrNull7 = .GetSyncedEntityOrNull()
		ulong local34 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean6 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull7, syncedEntityOrNull7) //(Entity lhs, Entity rhs)

		if (boolean6 == False)
            goto INSN_182007B73
        endif

		syncedEntityOrNull7.Add()

		INSN_182007B73:

		Unity.Entities.Entity syncedEntityOrNull8 = .GetSyncedEntityOrNull()
		ulong local39 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean7 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull8, syncedEntityOrNull8) //(Entity lhs, Entity rhs)

		if (boolean7 == False)
            goto INSN_182007BD9
        endif

		syncedEntityOrNull8.Add()

		INSN_182007BD9:

		Unity.Entities.Entity syncedEntityOrNull9 = .GetSyncedEntityOrNull()
		ulong local44 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean8 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull9, syncedEntityOrNull9) //(Entity lhs, Entity rhs)

		if (boolean8 == False)
            goto INSN_182007C42
        endif

		syncedEntityOrNull9.Add()

		INSN_182007C42:

		Unity.Entities.Entity syncedEntityOrNull10 = .GetSyncedEntityOrNull()
		ulong local49 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean9 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull10, syncedEntityOrNull10) //(Entity lhs, Entity rhs)

		if (boolean9 == False)
            goto INSN_182007CAB
        endif

		syncedEntityOrNull10.Add()

		INSN_182007CAB:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	System.Void AddEquipmentEntityIfNotNull(Unity.Entities.Entity equipmentEntity, Unity.Collections.NativeList`1<Unity.Entities.Entity> equipment)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( != 0)

		    equipment.Add()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	System.Void UnequipItem(ProjectM.EquipmentType equipmentType)
		System.Int32 local2 = equipmentType.value__

		if (local2 <= 9)
		     += 0
		    ulong local3 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    this. = 0
		    ulong local5 = 0

		    [instruction error - managed method being called is null]
		    this.ArmorHeadgearSlotId = NetworkedEntity
		    return
		    ulong local6 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local8 = 0
		    this.ArmorChestSlotEntity._Entity.Version = NetworkedEntity

		    [instruction error - managed method being called is null]
		    this.ArmorChestSlotId = NetworkedEntity
		    return
		    ulong local9 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local11 = 0
		    this.WeaponSlotEntity._Entity.Version = NetworkedEntity

		    [instruction error - managed method being called is null]
		    this.WeaponSlotId = NetworkedEntity
		    return
		    ulong local12 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local14 = 0
		    this.GrimoireSlotEntity._Entity.Version = NetworkedEntity

		    [instruction error - managed method being called is null]
		    this.GrimoireSlotId = NetworkedEntity
		    return
		    ulong local15 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local17 = 0
		    this.ArmorFootgearSlotEntity._Entity.Version = NetworkedEntity

		    [instruction error - managed method being called is null]
		    this.ArmorFootgearSlotId = NetworkedEntity
		    return
		    ulong local18 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local20 = 0
		    this.ArmorLegsSlotEntity._Entity.Version = NetworkedEntity

		    [instruction error - managed method being called is null]
		    this.ArmorLegsSlotId = NetworkedEntity
		    return
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local23 = 0
		    this.ClothLegsSlotEntity._Entity.Version = NetworkedEntity

		    [instruction error - managed method being called is null]
		    this.ClothLegsSlotId = NetworkedEntity
		    return
		    ulong local24 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local26 = 0
		    this.ClothChestSlotEntity._Entity.Version = NetworkedEntity

		    [instruction error - managed method being called is null]
		    this.ClothChestSlotId = NetworkedEntity
		    return
		    ulong local27 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local29 = 0
		    this.CloakSlotEntity._Entity.Version = NetworkedEntity

		    [instruction error - managed method being called is null]
		    this.CloakSlotId = NetworkedEntity
		    return
		    ulong local30 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local32 = 0
		    this.ArmorGlovesSlotEntity._Entity.Version = NetworkedEntity

		    [instruction error - managed method being called is null]
		    this.ArmorGlovesSlotId = NetworkedEntity
		endif
        
		return
		 += NetworkedEntity



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	System.Void Reset()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.ArmorChestSlotEntity._Entity.Version = NetworkedEntity
		this.ArmorChestSlotId = 
		ulong local4 = 0

		[instruction error - managed method being called is null]
		ulong local5 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.CloakSlotEntity._Entity.Version = NetworkedEntity
		this.CloakSlotId = NetworkedEntity
		ulong local7 = 0

		[instruction error - managed method being called is null]
		ulong local8 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.ArmorFootgearSlotEntity._Entity.Version = NetworkedEntity
		this.ArmorFootgearSlotId = NetworkedEntity
		ulong local10 = 0

		[instruction error - managed method being called is null]
		ulong local11 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.GrimoireSlotEntity._Entity.Version = NetworkedEntity
		this.GrimoireSlotId = NetworkedEntity
		ulong local13 = 0

		[instruction error - managed method being called is null]
		ulong local14 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this. = 0
		this.ArmorHeadgearSlotId = NetworkedEntity
		ulong local16 = 0

		[instruction error - managed method being called is null]
		ulong local17 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.ArmorLegsSlotEntity._Entity.Version = NetworkedEntity
		this.ArmorLegsSlotId = NetworkedEntity
		ulong local19 = 0

		[instruction error - managed method being called is null]
		ulong local20 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.ClothChestSlotEntity._Entity.Version = NetworkedEntity
		this.ClothChestSlotId = NetworkedEntity
		ulong local22 = 0

		[instruction error - managed method being called is null]
		ulong local23 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.ClothLegsSlotEntity._Entity.Version = NetworkedEntity
		this.ClothLegsSlotId = NetworkedEntity
		ulong local25 = 0

		[instruction error - managed method being called is null]
		ulong local26 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.WeaponSlotEntity._Entity.Version = NetworkedEntity
		this.WeaponSlotId = NetworkedEntity
		ulong local28 = 0

		[instruction error - managed method being called is null]
		ulong local29 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.ArmorGlovesSlotEntity._Entity.Version = NetworkedEntity
		this.ArmorGlovesSlotId = NetworkedEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	System.Single GetFullLevel()
		System.UInt16 _Identifier = this.WeaponLevel._Identifier

		[instruction error - managed method being called is null]
		System.UInt16 _Identifier2 = this.SpellLevel._Identifier

		[instruction error - managed method being called is null]
		System.UInt16 _Identifier3 = this.ArmorLevel._Identifier

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Equipment
	static System.Single ConvertEquipmentLevel(System.Single equipment, ProjectM.Equipment/GearType gearType)

		if (gearType != 0)

		    if (gearType != 0)

		        if (gearType != 1)
		            ulong local2 = 0
		            return local2
		        endif
                
		        System.Single local3 = equipment / 10
		        return local3
		    endif
            
		    System.Single local4 = equipment / 10
		    System.Single local5 = local4 * 3
		    return local5


