Type: DropInventoryJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/DropInventoryJob
	System.Void Execute(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation)
		ulong local7 = 0
		System.Int32 96 = 96
		  = translation.

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)
		ulong local11 = 0

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.ControlledBy item = .Item
		        Unity.Entities.Entity playerContainerPrefab = this.PlayerContainerPrefab

		        Unity.Entities.Entity entity = .Instantiate(playerContainerPrefab) //(Entity e)

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		        Unity.Entities.Entity playerContainerPrefab2 = this.PlayerContainerPrefab

		        System.Boolean boolean3 = .HasComponent(playerContainerPrefab2) //(Entity entity)

		        if (boolean3 != False)

		            [instruction error - managed method being called is null]
		              = boolean3.

		            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		            [instruction error - managed method being called is null]
		        endif
                
		        Unity.Entities.Entity playerContainerPrefab3 = this.PlayerContainerPrefab

		        System.Boolean boolean4 = .HasComponent(playerContainerPrefab3) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_18068B39D
                endif

		        System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_18068B39D
                endif

		        T item2 = .Item
		          = .

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        INSN_18068B39D:

		        if ( <= local11)
                    goto INSN_18068B50B
                endif
		        Unity.Collections.NativeArray`1<ProjectM.Buff> deathPvPTimerBuffs = this.DeathPvPTimerBuffs

		        [instruction error - managed method being called is null]

		        if (deathPvPTimerBuffs != 0)
                    goto INSN_18068B3F9
                endif
		        local11 += 1
		        local11 += 24

		        INSN_18068B3F9:
		    else

		        System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		        if (boolean6 == False)
		            Unity.Entities.Entity containerPrefab = this.ContainerPrefab

		            Unity.Entities.Entity entity2 = .Instantiate(containerPrefab) //(Entity e)
		        else
		            Unity.Entities.Entity servantContainerPrefab = this.ServantContainerPrefab

		            Unity.Entities.Entity entity3 = .Instantiate(servantContainerPrefab) //(Entity e)
		            Unity.Entities.Entity servantContainerPrefab2 = this.ServantContainerPrefab
		            System.Int64 local38 = 1

		            System.Boolean boolean7 = .HasComponent(servantContainerPrefab2) //(Entity entity)

		            if (boolean7 != False)

		                System.Boolean boolean8 = .HasComponent(entity) //(Entity entity)

		                if (boolean8 != False)

		                    T item3 = .Item
		                      = .

		                    .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		                    [instruction error - managed method being called is null]
		                endif
                        

		                System.Boolean boolean9 = .HasComponent(entity) //(Entity entity)

		                if (boolean9 == False)
                            goto INSN_18068B7C1
                        endif

		                Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		                System.Int32 length = .Length

		                if (length <= 0)
                            goto INSN_18068B7C1
                        endif

		                T item5 = .Item
		                  = .

		                System.Boolean boolean10 = .HasComponent()

		                if (boolean10 == False)
                            goto INSN_18068B6F6
                        endif

		                T item6 = .Item

		                [instruction error - managed method being called is null]

		                if (item6 != 0)
                            goto INSN_18068B6F6
                        endif

		                System.Boolean boolean11 = .HasComponent()

		                if (boolean11 != False)
                            goto INSN_18068B75F
                        endif

		                System.Boolean boolean12 = .HasComponent()

		                if (boolean12 != False)
                            goto INSN_18068B717
                        endif

		                System.Boolean boolean13 = .HasComponent(entity) //(Entity entity)

		                if (boolean13 == False)
                            goto INSN_18068B6F6
                        endif

		                T item7 = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                System.Boolean boolean14 = ProjectM.ModifiableBool.op_Implicit()

		                if (boolean14 == False)
                            goto INSN_18068B6F6
                        endif

		                INSN_18068B6F6:
		                local11 += 1

		                System.Int32 length2 = .Length

		                INSN_18068B717:

		                T item8 = .Item

		                INSN_18068B75F:

		                T item9 = .Item
		                  = .
		                  = .
		                  = .

		                INSN_18068B7C1:

		                .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		                [instruction error - managed method being called is null]

		                .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		                [instruction error - managed method being called is null]

		                System.Boolean boolean15 = .HasComponent(entity) //(Entity entity)

		                if (boolean15 == False)
                            goto INSN_18068BA27
                        endif

		                T item10 = .Item
		                  = .
		                  = .
		                  = this.

		                System.Boolean boolean16 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer()

		                if (boolean16 == False)
                            goto INSN_18068BA27
                        endif

		                System.Int32 length3 = .Length

		                if (length3 <= 0)
                            goto INSN_18068BA27
                        endif

		                T item11 = .Item
		                ulong local70 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (item11 == 0)
                            goto INSN_18068B9A1
                        endif

		                System.Int32 int32 = .Add(item11) //(T elem)

		                INSN_18068B9A1:

		                ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()
		                ulong local75 = 0

		                .set_Item(local11, item9) //(Int32 index, T value)
		                local11 += 1

		                System.Int32 length4 = .Length

		                INSN_18068BA27:

		                ..ctor()
		                  = this.

		                System.Boolean boolean17 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer()

		                if (boolean17 == False)
                            goto INSN_18068BC84
                        endif

		                System.Int32 length5 = .Length

		                if (length5 <= 0)
                            goto INSN_18068BC84
                        endif

		                T item12 = .Item

		                T item13 = .Item

		                System.Boolean boolean18 = .TryGetValue()

		                if (boolean18 == False)
                            goto INSN_18068BBA6
                        endif

		                if (local38 != 0)
                            goto INSN_18068BB74
                        endif

		                this.DrainDurability()

		                INSN_18068BB74:

		                if (local38 == 2)
                            goto INSN_18068BBA6
                        endif

		                System.Boolean soulBound = this.SoulBound

		                if (soulBound != False)
                            goto INSN_18068BC6A
                        endif

		                System.Boolean bloodBound = this.BloodBound

		                if (bloodBound != False)
                            goto INSN_18068BC6A
                        endif

		                INSN_18068BBA6:
		                ulong local92 = 0

		                System.Int64 workingSet = System.Environment.WorkingSet

		                [instruction error - managed method being called is null]

		                if (workingSet == constant175)
                            goto INSN_18068BBFA
                        endif

		                System.Int32 int322 = .Add(workingSet) //(T elem)

		                INSN_18068BBFA:

		                ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()
		                ulong local96 = 0

		                .set_Item()

		                INSN_18068BC6A:
		                local11 += 1

		                System.Int32 length6 = .Length

		                INSN_18068BC84:

		                System.Boolean boolean19 = .HasComponent(entity) //(Entity entity)

		                if (boolean19 == False)
                            goto INSN_18068BF8D
                        endif

		                T item14 = .Item
		                this.GetEquipment = constant186
		                  = .
		                this.GetEquipment = constant165
		                  = .
		                this.GetEquipment = constant186
		                  = .
		                this.GetEquipment = constant165
		                  = .
		                this.GetEquipment = constant186
		                  = .
		                this.GetEquipment = constant165
		                  = .
		                this.GetEquipment = constant186
		                  = .
		                this.GetEquipment = constant186
		                this.GetEquipment = constant187
		                  = .
		                this.GetEquipment = constant186
		                  = .
		                this.GetEquipment = constant187
		                  = .
		                this.GetEquipment = constant186
		                  = .
		                this.GetEquipment = constant187
		                  = .
		                this.GetEquipment = constant186
		                  = .
		                this.GetEquipment = item14

		                ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()

		                Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		                ulong local105 = 0

		                System.Int64 workingSet2 = System.Environment.WorkingSet

		                [instruction error - managed method being called is null]

		                if (workingSet2 == constant189)
                            goto INSN_18068BECF
                        endif
		                ulong local108 = 0

		                ProjectM.PrefabGUID equipmentItemId = syncedEntityOrNull.GetEquipmentItemId(local11) //(EquipmentType equipmentType)
		                System.Int32 local110 = equipmentItemId.GuidHash
		                System.Int32 local111 = equipmentItemId.GuidHash

		                System.Boolean boolean20 = .TryGetValue(local110, local108) //(TKey key, TValue& item)

		                if (boolean20 == False)
                            goto INSN_18068BE37
                        endif

		                if (entity == 0)
                            goto INSN_18068BE0B
                        endif

		                System.Boolean isInventoryEquipped = ProjectM.EquipmentTypeExtensions.IsInventoryEquipped(local11) //(EquipmentType equipmentType)

		                if (isInventoryEquipped != False)
                            goto INSN_18068BE0B
                        endif

		                if (local38 != 0)
                            goto INSN_18068BE0B
                        endif

		                this.DrainDurability(syncedEntityOrNull, local108) //(Entity entity, NativeList`1& droppedDurabilityItems)

		                INSN_18068BE0B:

		                System.Boolean bloodBound2 = this.BloodBound

		                if (bloodBound2 != False)
                            goto INSN_18068BECF
                        endif

		                System.Boolean soulBound2 = this.SoulBound

		                if (soulBound2 != False)
                            goto INSN_18068BECF
                        endif

		                INSN_18068BE37:

		                System.Boolean isInventoryEquipped2 = ProjectM.EquipmentTypeExtensions.IsInventoryEquipped(local11) //(EquipmentType equipmentType)

		                if (isInventoryEquipped2 != False)
                            goto INSN_18068BEBD
                        endif

		                [instruction error - managed method being called is null]
		                  = isInventoryEquipped2.

		                System.Int32 int323 = .Add(syncedEntityOrNull) //(T elem)

		                INSN_18068BEBD:
		                ulong local124 = 0

		                .UnequipItem(local11) //(EquipmentType equipmentType)

		                INSN_18068BECF:
		                local11 += 1
		                  = int323.
		                local11.m_value = constant208
		                  = int323.
		                local11. = constant187
		                  = int323.
		                local11. = constant208
		                  = int323.
		                local11. = constant187
		                  = int323.
		                local11. = constant208
		                  = int323.
		                local11. = constant187
		                  = int323.
		                local11. = constant208
		                System.Int32 128 = 128
		                  = int323.
		                  = int323.
		                  = int323.
		                  = int323.
		                  = int323.
		                  = int323.

		                .set_Item(entity, local124) //(Entity entity, T value)

		                INSN_18068BF8D:

		                System.Boolean boolean21 = .HasComponent(entity) //(Entity entity)

		                if (boolean21 == False)
                            goto INSN_18068C1B2
                        endif

		                T item15 = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                ProjectM.NetworkedEntity equipmentEntity2 = .GetEquipmentEntity()

		                Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()
		                ulong local132 = 0

		                System.Int64 workingSet3 = System.Environment.WorkingSet

		                [instruction error - managed method being called is null]

		                if (workingSet3 == constant220)
                            goto INSN_18068C137
                        endif
		                ulong local135 = 0

		                ProjectM.PrefabGUID equipmentItemId2 = syncedEntityOrNull2.GetEquipmentItemId(local11) //(EquipmentType equipmentType)
		                System.Int32 local137 = equipmentItemId2.GuidHash
		                System.Int32 local138 = equipmentItemId2.GuidHash

		                System.Boolean boolean22 = .TryGetValue(local137, local135) //(TKey key, TValue& item)

		                if (boolean22 == False)
                            goto INSN_18068C0AB
                        endif

		                System.Boolean bloodBound3 = .BloodBound

		                if (bloodBound3 != False)
                            goto INSN_18068C137
                        endif

		                INSN_18068C0AB:

		                [instruction error - managed method being called is null]
		                  = bloodBound3.

		                System.Int32 int324 = .Add(syncedEntityOrNull2) //(T elem)
		                ulong local144 = 0

		                .UnequipItem(local11) //(EquipmentType equipmentType)

		                INSN_18068C137:
		                local11 += 1

		                .set_Item(entity, local144) //(Entity entity, T value)

		                INSN_18068C1B2:

		                System.Int32 length7 = .Length

		                if (length7 <= 0)
                            goto INSN_18068C224
                        endif

		                T item16 = .Item

		                System.Int32 int325 = .Add()

		                INSN_18068C224:
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/DropInventoryJob
	System.Void DrainDurability(Unity.Entities.Entity entity, Unity.Collections.NativeList`1<ProjectM.InventoryBuffer>& droppedDurabilityItems)
		ulong local3 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		    System.Single durabilityLossFactor = this.DurabilityLossFactor
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    [instruction error - managed method being called is null]

		    if (item == 0)

		        if (durabilityLossFactor > constant19)
		        endif
                
		    endif
            
		    System.Single durabilityLossResourceFactor = this.DurabilityLossResourceFactor
		    System.Single local10 = durabilityLossResourceFactor * this.DurabilityLossFactor
		    durabilityLossFactor = local10

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_18068AC2E
            endif

		    if (local10 <= durabilityLossFactor)
                goto INSN_18068AC31
            endif

		    INSN_18068AC2E:
		    local10 = durabilityLossFactor

		    INSN_18068AC31:
		      = this.
		    Unity.Entities.BufferFromEntity`1<ProjectM.ItemRepairBuffer> getItemRepairCostBuffer = this.GetItemRepairCostBuffer

		    Unity.Collections.NativeList`1<ProjectM.ItemRepairBuffer> repairCost = .GetRepairCost()
		    ulong local16 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_18068AE36
            endif

		    ProjectM.ItemRepairBuffer item2 = .Item
		    ProjectM.PrefabGUID local20 = item2.Guid

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 == False)
                goto INSN_18068AE02
            endif
		    ulong local22 = 0

		    System.Int32 length2 = droppedDurabilityItems.Length

		    if (length2 <= 0)
                goto INSN_18068ADCF
            endif

		    T item3 = .Item
		    ulong local25 = 0
		    ProjectM.PrefabGUID local26 = item2.Guid

		    [instruction error - managed method being called is null]

		    if (item3 == 0)
                goto INSN_18068ADB6
            endif
		    item3 -= constant36

		    if (item3 <= 0)
                goto INSN_18068ADB6
            endif
		    if (item3 >= item2) ProjectM.PrefabGUID local27 = item2.Guid
		     += local27
		    item2 -= local27

		    droppedDurabilityItems.set_Item(local22, local25) //(Int32 index, T value)

		    INSN_18068ADB6:
		    local22 += 1

		    System.Int32 length3 = droppedDurabilityItems.Length

		    INSN_18068ADCF:

		    if (item2 <= 0)
                goto INSN_18068AE02
            endif
		    ulong local29 = 0

		    droppedDurabilityItems.Add(local29) //(T& value)

		    INSN_18068AE02:
		    local16 += 1

		    System.Int32 length4 = .Length

		    INSN_18068AE36:

		    local22.set_Item()
		endif
        
		return


