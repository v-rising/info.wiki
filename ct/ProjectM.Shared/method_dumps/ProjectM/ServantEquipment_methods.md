Type: ServantEquipment


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
	static System.Boolean CanEquip(ProjectM.EquipmentType equipmentType)

		if ( <= 4)
		    return True
		endif
        
		System.Boolean local1 = equipmentType == 9
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
	System.Boolean IsEquipped(Unity.Entities.Entity itemEntity)

		System.Boolean isEquipped = this.IsEquipped()
		return isEquipped



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
	System.Void SetEquipped(ProjectM.EquipmentType equipmentType, Unity.Entities.Entity itemEntity, ProjectM.PrefabGUID itemId)
		System.Int32 local4 = itemId.GuidHash
		System.Int32 local5 = equipmentType.value__
		System.Int32 local6 = local5 - 1

		if (local6 <= 8)
		     += constant5

		    [instruction error - managed method being called is null]
		      = local6.
		    this. = 0
		    this.ArmorChestSlotId = local4

		    [instruction error - managed method being called is null]
		      = local6.
		    this.WeaponSlotEntity._Entity.Version = local6
		    this.WeaponSlotId = local4

		    [instruction error - managed method being called is null]
		      = local6.
		    this.GrimoireSlotEntity._Entity.Version = local6
		    this.GrimoireSlotId = local4

		    [instruction error - managed method being called is null]
		      = local6.
		    this.ArmorFootgearSlotEntity._Entity.Version = local6
		    this.ArmorFootgearSlotId = local4

		    [instruction error - managed method being called is null]
		      = local6.
		    this.ArmorLegsSlotEntity._Entity.Version = local6
		    this.ArmorLegsSlotId = local4

		    [instruction error - managed method being called is null]
		      = local6.
		    this.ArmorGlovesSlotEntity._Entity.Version = local6
		    this.ArmorGlovesSlotId = local4
		endif
        
		return
		equipmentType -= NetworkedEntity
		equipmentType += local6
		equipmentType -= NetworkedEntity
		 -= constant43
		 -= equipmentType
		 -= equipmentType
		 += local6



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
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
                goto INSN_182EE23E1
            endif

		    INSN_182EE23E1:

		    Unity.Entities.Entity syncedEntityOrNull3 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull3 == 0)
                goto INSN_182EE2404
            endif

		    INSN_182EE2404:

		    Unity.Entities.Entity syncedEntityOrNull4 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull4 == 0)
                goto INSN_182EE2427
            endif

		    INSN_182EE2427:

		    Unity.Entities.Entity syncedEntityOrNull5 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull5 == 0)
                goto INSN_182EE244A
            endif

		    INSN_182EE244A:

		    Unity.Entities.Entity syncedEntityOrNull6 = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull6 == 0)
                goto INSN_182EE246D
            endif

		    INSN_182EE246D:
		    System.Boolean local23 = constant13 != 10
		    return local23
		endif
        
		ulong local24 = 0
		return local24



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
	System.Boolean IsEquipped(ProjectM.PrefabGUID itemType, ProjectM.EquipmentType& equipmentType)
		ulong local3 = 0
		System.Int32 local4 = itemType.GuidHash

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)
		    ProjectM.PrefabGUID armorChestSlotId = this.ArmorChestSlotId

		    [instruction error - managed method being called is null]

		    if ( != 0)
		    endif
            
		    ProjectM.PrefabGUID weaponSlotId = this.WeaponSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182EE2507
            endif

		    INSN_182EE2507:
		    ProjectM.PrefabGUID grimoireSlotId = this.GrimoireSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182EE251E
            endif

		    INSN_182EE251E:
		    ProjectM.PrefabGUID armorFootgearSlotId = this.ArmorFootgearSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182EE2535
            endif

		    INSN_182EE2535:
		    ProjectM.PrefabGUID armorLegsSlotId = this.ArmorLegsSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182EE254C
            endif

		    INSN_182EE254C:
		    ProjectM.PrefabGUID armorGlovesSlotId = this.ArmorGlovesSlotId

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182EE2563
            endif

		    INSN_182EE2563:
		    System.Boolean local18 = constant8 != 10
		    return local18
		endif
        
		ulong local19 = 0
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
	System.Boolean IsEquipped(ProjectM.EquipmentType equipmentType)
		System.Int32 local2 = equipmentType.value__

		ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()
		ulong local5 = 0
		System.Int32 version = equipmentEntity._Entity.Version

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		return version



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
	ProjectM.NetworkedEntity GetEquipmentEntity(ProjectM.EquipmentType equipmentType)

		if (NetworkedEntity <= 8)
		     += constant5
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
		 += NetworkedEntity
		 += this
		 += NetworkedEntity
		 += this
		 += this
		 += this
		 += this
		 += NetworkedEntity
		 += this



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
	ProjectM.PrefabGUID GetEquipmentItemId(ProjectM.EquipmentType equipmentType)

		if (equipmentType <= 8)
		    System.Int32 local2 = equipmentType.value__
		    equipmentType += constant2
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
		    ProjectM.PrefabGUID armorGlovesSlotId = this.ArmorGlovesSlotId
		    return armorGlovesSlotId
		endif
        
		ulong local9 = 0

		[instruction error - managed method being called is null]
		return 
		local9 += 



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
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
            goto INSN_182EE1FB5
        endif

		syncedEntityOrNull2.Add()

		INSN_182EE1FB5:

		Unity.Entities.Entity syncedEntityOrNull3 = .GetSyncedEntityOrNull()
		ulong local14 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean2 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull3, syncedEntityOrNull3) //(Entity lhs, Entity rhs)

		if (boolean2 == False)
            goto INSN_182EE201B
        endif

		syncedEntityOrNull3.Add()

		INSN_182EE201B:

		Unity.Entities.Entity syncedEntityOrNull4 = .GetSyncedEntityOrNull()
		ulong local19 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean3 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull4, syncedEntityOrNull4) //(Entity lhs, Entity rhs)

		if (boolean3 == False)
            goto INSN_182EE2081
        endif

		syncedEntityOrNull4.Add()

		INSN_182EE2081:

		Unity.Entities.Entity syncedEntityOrNull5 = .GetSyncedEntityOrNull()
		ulong local24 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean4 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull5, syncedEntityOrNull5) //(Entity lhs, Entity rhs)

		if (boolean4 == False)
            goto INSN_182EE20E7
        endif

		syncedEntityOrNull5.Add()

		INSN_182EE20E7:

		Unity.Entities.Entity syncedEntityOrNull6 = .GetSyncedEntityOrNull()
		ulong local29 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean5 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull6, syncedEntityOrNull6) //(Entity lhs, Entity rhs)

		if (boolean5 == False)
            goto INSN_182EE214D
        endif

		syncedEntityOrNull6.Add()

		INSN_182EE214D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
	System.Void AddEquipmentEntityIfNotNull(Unity.Entities.Entity equipmentEntity, Unity.Collections.NativeList`1<Unity.Entities.Entity> equipment)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( != 0)

		    equipment.Add()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
	System.Void UnequipItem(ProjectM.EquipmentType equipmentType)
		System.Int32 local2 = equipmentType.value__
		System.Int32 local3 = local2 - 1

		if (local3 <= 8)
		     += 0
		    ulong local4 = 0

		    [instruction error - managed method being called is null]
		    local2 = local3

		    [instruction error - managed method being called is null]
		      = local3.
		    this. = 0
		    ulong local6 = 0

		    System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local6, local2) //(Int32 culture, Boolean bUseUserOverride)
		    this.ArmorChestSlotId = cultureData
		    return
		    ulong local8 = 0

		    System.Globalization.CultureData cultureData2 = System.Globalization.CultureData.GetCultureData(local8, local2) //(Int32 culture, Boolean bUseUserOverride)

		    [instruction error - managed method being called is null]
		    ulong local11 = 0
		      = cultureData2.
		    this.WeaponSlotEntity._Entity.Version = cultureData2

		    [instruction error - managed method being called is null]
		    this.WeaponSlotId = cultureData2
		    return
		    ulong local12 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local14 = 0
		      = cultureData2.
		    this.GrimoireSlotEntity._Entity.Version = cultureData2

		    [instruction error - managed method being called is null]
		    this.GrimoireSlotId = cultureData2
		    return
		    ulong local15 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local17 = 0
		      = cultureData2.
		    this.ArmorFootgearSlotEntity._Entity.Version = cultureData2

		    [instruction error - managed method being called is null]
		    this.ArmorFootgearSlotId = cultureData2
		    return
		    ulong local18 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local20 = 0
		      = cultureData2.
		    this.ArmorLegsSlotEntity._Entity.Version = cultureData2

		    [instruction error - managed method being called is null]
		    this.ArmorLegsSlotId = cultureData2
		    return
		    ulong local21 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    ulong local23 = 0
		      = cultureData2.
		    this.ArmorGlovesSlotEntity._Entity.Version = cultureData2

		    [instruction error - managed method being called is null]
		    this.ArmorGlovesSlotId = cultureData2
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
	System.Void Reset()
		ulong local1 = 0

		[instruction error - managed method being called is null]
		ulong local2 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this. = 0
		this.ArmorChestSlotId = 
		ulong local4 = 0

		[instruction error - managed method being called is null]
		ulong local5 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.ArmorFootgearSlotEntity._Entity.Version = NetworkedEntity
		this.ArmorFootgearSlotId = NetworkedEntity
		ulong local7 = 0

		[instruction error - managed method being called is null]
		ulong local8 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.GrimoireSlotEntity._Entity.Version = NetworkedEntity
		this.GrimoireSlotId = NetworkedEntity
		ulong local10 = 0

		[instruction error - managed method being called is null]
		ulong local11 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.ArmorLegsSlotEntity._Entity.Version = NetworkedEntity
		this.ArmorLegsSlotId = NetworkedEntity
		ulong local13 = 0

		[instruction error - managed method being called is null]
		ulong local14 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.WeaponSlotEntity._Entity.Version = NetworkedEntity
		this.WeaponSlotId = NetworkedEntity
		ulong local16 = 0

		[instruction error - managed method being called is null]
		ulong local17 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		this.ArmorGlovesSlotEntity._Entity.Version = NetworkedEntity
		this.ArmorGlovesSlotId = NetworkedEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantEquipment
	static System.Single ConvertEquipmentLevel(System.Single equipment, ProjectM.ServantEquipment/GearType gearType)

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


