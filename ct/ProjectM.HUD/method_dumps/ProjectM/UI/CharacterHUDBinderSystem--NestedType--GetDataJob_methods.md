Type: GetDataJob


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/GetDataJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local7 = 0
		ulong local10 = 0

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.TranslationType

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .GetNativeArray<Unity.Transforms.Translation>()

		Unity.Collections.NativeArray`1<ProjectM.CharacterHUD> nativeArray3 = .GetNativeArray<ProjectM.CharacterHUD>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.CheckOnScreen> checkOnScreenType = this.CheckOnScreenType

		Unity.Collections.NativeArray`1<ProjectM.CheckOnScreen> nativeArray4 = .GetNativeArray<ProjectM.CheckOnScreen>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Health> healthType = this.HealthType

		Unity.Collections.NativeArray`1<ProjectM.Health> nativeArray5 = .GetNativeArray<ProjectM.Health>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.UI.HealthBarHUD> healthBarHUDType = this.HealthBarHUDType

		Unity.Collections.NativeArray`1<ProjectM.UI.HealthBarHUD> nativeArray6 = .GetNativeArray<ProjectM.UI.HealthBarHUD>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.PlayerCharacter> playerCharacterType = this.PlayerCharacterType

		System.Boolean boolean = chunk.Has<ProjectM.PlayerCharacter>(playerCharacterType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.AggroConsumer> aggroConsumerType = this.AggroConsumerType

		System.Boolean boolean2 = chunk.Has<ProjectM.AggroConsumer>(aggroConsumerType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.UnitLevel> unitLevelType = this.UnitLevelType

		System.Boolean boolean3 = chunk.Has<ProjectM.UnitLevel>(unitLevelType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.UnitStats> unitStatsType = this.UnitStatsType

		System.Boolean boolean4 = chunk.Has<ProjectM.UnitStats>(unitStatsType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.ServantPower> servantPowerType = this.ServantPowerType

		System.Boolean boolean5 = chunk.Has<ProjectM.ServantPower>(servantPowerType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.AbilityBar_Client> abilityBar_ClientType = this.AbilityBar_ClientType

		System.Boolean boolean6 = chunk.Has<ProjectM.AbilityBar_Client>(abilityBar_ClientType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.UI.CharacterHudProgressBar> characterHudProgressBarType = this.CharacterHudProgressBarType

		System.Boolean boolean7 = chunk.Has<ProjectM.UI.CharacterHudProgressBar>(characterHudProgressBarType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.BloodConsumeSource> bloodConsumeSourceType = this.BloodConsumeSourceType

		System.Boolean boolean8 = chunk.Has<ProjectM.BloodConsumeSource>(bloodConsumeSourceType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns> abilityChargeCooldownsType = this.AbilityChargeCooldownsType

		System.Boolean boolean9 = chunk.Has<ProjectM.BloodConsumeSource>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.JumpFromCliffs> jumpDownType = this.JumpDownType

		System.Boolean boolean10 = chunk.Has<ProjectM.JumpFromCliffs>(jumpDownType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Equipment> equipmentType = this.EquipmentType

		System.Boolean boolean11 = chunk.Has<ProjectM.Equipment>(equipmentType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.NameableInteractable> nameableInteractableType = this.NameableInteractableType

		System.Boolean boolean12 = chunk.Has<ProjectM.NameableInteractable>(nameableInteractableType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.ServantConnectedCoffin> servantConnectedCoffinType = this.ServantConnectedCoffinType

		System.Boolean boolean13 = chunk.Has<ProjectM.ServantConnectedCoffin>(servantConnectedCoffinType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.AggroConsumer> aggroConsumerType2 = this.AggroConsumerType

		Unity.Collections.NativeArray`1<ProjectM.AggroConsumer> nativeArray7 = .GetNativeArray<ProjectM.AggroConsumer>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Energy> energyType = this.EnergyType

		Unity.Collections.NativeArray`1<ProjectM.Energy> nativeArray8 = .GetNativeArray<ProjectM.Energy>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.UnitLevel> unitLevelType2 = this.UnitLevelType

		Unity.Collections.NativeArray`1<ProjectM.UnitLevel> nativeArray9 = .GetNativeArray<ProjectM.UnitLevel>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.UnitStats> unitStatsType2 = this.UnitStatsType

		Unity.Collections.NativeArray`1<ProjectM.UnitStats> nativeArray10 = .GetNativeArray<ProjectM.UnitStats>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.ServantPower> servantPowerType2 = this.ServantPowerType

		Unity.Collections.NativeArray`1<ProjectM.ServantPower> nativeArray11 = .GetNativeArray<ProjectM.ServantPower>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.JumpFromCliffs> jumpDownType2 = this.JumpDownType

		Unity.Collections.NativeArray`1<ProjectM.JumpFromCliffs> nativeArray12 = .GetNativeArray<ProjectM.JumpFromCliffs>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.AbilityBar_Client> abilityBar_ClientType2 = this.AbilityBar_ClientType

		Unity.Collections.NativeArray`1<ProjectM.AbilityBar_Client> nativeArray13 = .GetNativeArray<ProjectM.AbilityBar_Client>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.UI.CharacterHudProgressBar> characterHudProgressBarType2 = this.CharacterHudProgressBarType

		Unity.Collections.NativeArray`1<ProjectM.UI.CharacterHudProgressBar> nativeArray14 = .GetNativeArray<ProjectM.UI.CharacterHudProgressBar>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.BloodConsumeSource> bloodConsumeSourceType2 = this.BloodConsumeSourceType

		Unity.Collections.NativeArray`1<ProjectM.BloodConsumeSource> nativeArray15 = .GetNativeArray<ProjectM.BloodConsumeSource>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Equipment> equipmentType2 = this.EquipmentType

		Unity.Collections.NativeArray`1<ProjectM.Equipment> nativeArray16 = .GetNativeArray<ProjectM.Equipment>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns> abilityChargeCooldownsType2 = this.AbilityChargeCooldownsType

		Unity.Entities.BufferAccessor`1<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns> bufferAccessor = .GetBufferAccessor<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.InventoryBuffer> inventoryType = this.InventoryType

		Unity.Entities.BufferAccessor`1<ProjectM.InventoryBuffer> bufferAccessor2 = .GetBufferAccessor<ProjectM.InventoryBuffer>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.NameableInteractable> nameableInteractableType2 = this.NameableInteractableType

		Unity.Collections.NativeArray`1<ProjectM.NameableInteractable> nativeArray17 = .GetNativeArray<ProjectM.NameableInteractable>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.ServantConnectedCoffin> servantConnectedCoffinType2 = this.ServantConnectedCoffinType

		Unity.Collections.NativeArray`1<ProjectM.ServantConnectedCoffin> nativeArray18 = .GetNativeArray<ProjectM.ServantConnectedCoffin>()
		ulong local101 = 0

		if (local4 < )
		    System.Int32 0 = 0

		    if (nativeArray18 != 0)

		        if (nativeArray18 != 0)
		            System.Int32 0 = 0

		            ProjectM.CharacterHUD elementAsRef = SLSNativeArrayExtensions.GetElementAsRef<ProjectM.CharacterHUD>()
		            ProjectM.ModifiableBool hideHUD = elementAsRef.HideHUD

		            System.Boolean boolean14 = ProjectM.ModifiableBool.op_Implicit(hideHUD) //(ModifiableBool e)

		            if (boolean14 == False)
		                System.Single single = this.LocalPlayerPosition.z
		                Unity.Collections.NativeArray`1<Unity.Entities.Entity> entitiesWithHideHudBuffs = this.EntitiesWithHideHudBuffs

		                System.Boolean boolean15 = Unity.Collections.NativeArrayExtensions.Contains<Unity.Entities.Entity, Unity.Entities.Entity>()

		                if (boolean15 == False)
		                    Unity.Entities.Entity pickedEntity = this.PickedEntity

		                    [instruction error - managed method being called is null]

		                    if (boolean15 != False)
		                    endif
                            
		                    ulong local113 = 0

		                    if (boolean == False)
                                goto INSN_1819FC2EF
                            endif

		                    System.Boolean boolean16 = .HasComponent()

		                    if (boolean16 == False)
                                goto INSN_1819FC2E6
                            endif

		                    T item = .Item

		                    INSN_1819FC2E6:

		                    INSN_1819FC2EF:

		                    if (this.ShowBloodHud == False)
                                goto INSN_1819FC301
                            endif
		                    System.Boolean local118 = boolean == False

		                    INSN_1819FC301:
		                    System.Int64 local119 = 1

		                    if (constant192 <= 2)
                                goto INSN_1819FC364
                            endif

		                    INSN_1819FC364:
		                    ulong local120 = 0
		                    ulong local121 = 0

		                    if ( == local121)
                                goto INSN_1819FC467
                            endif
		                    System.Int64 local122 = local4 * 76

		                    System.Boolean boolean17 = .TryGetSyncedEntity(local4) //(Entity& entity)

		                    if (boolean17 == False)
                                goto INSN_1819FC431
                            endif
		                    ulong local125 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]
		                    System.Int64 local127 = 1

		                    INSN_1819FC431:

		                    [instruction error - managed method being called is null]
		                    System.Int64 local130 = 1

		                    INSN_1819FC467:

		                    if (constant201 <= 8)
                                goto INSN_1819FC47E
                            endif

		                    INSN_1819FC47E:

		                    if (constant201 <= 4)
                                goto INSN_1819FC4F5
                            endif

		                    [instruction error - managed method being called is null]

		                    if (constant201 != 4)
                                goto INSN_1819FC500
                            endif

		                    INSN_1819FC4F5:

		                    if ( == 0)
                                goto INSN_1819FD6E3
                            endif

		                    INSN_1819FC500:

		                    if ( <= 0)
                                goto INSN_1819FC58B
                            endif
		                    Unity.Collections.NativeArray`1<ProjectM.Buff> buffs = this.AbsorbArrays.Buffs

		                    [instruction error - managed method being called is null]

		                    if (buffs != 0)
                                goto INSN_1819FC567
                            endif
		                    ProjectM.UI.CharacterHUDBinderSystem/AbsorbArrays absorbArrays = this.AbsorbArrays

		                    INSN_1819FC567:
		                    local4 += 1
		                    local4 += 24
		                    local4 += 12

		                    INSN_1819FC58B:

		                    ProjectM.UI.HealthBarHUD elementAsRef2 = SLSNativeArrayExtensions.GetElementAsRef<ProjectM.UI.HealthBarHUD>()

		                    if (local4 == )
                                goto INSN_1819FC5F0
                            endif

		                    System.Single single2 = Unity.Mathematics.math.max()
		                    elementAsRef2.StartHealth = single2
		                    elementAsRef2.GoalHealth = 0

		                    INSN_1819FC5F0:

		                    System.Single single3 = Unity.Mathematics.math.clamp()
		                    System.Single goalHealth = elementAsRef2.GoalHealth

		                    System.Single single4 = Unity.Mathematics.math.clamp(single3, local101, 1) //(Single x, Single a, Single b)
		                    elementAsRef2.CalculatedHealth = goalHealth

		                    [instruction error - managed method being called is null]

		                    System.Single single5 = Unity.Mathematics.math.max()
		                    System.Single calculatedHealth = elementAsRef2.CalculatedHealth

		                    if ( == 0)
                                goto INSN_1819FC743
                            endif

		                    if ( == 0)
                                goto INSN_1819FC743
                            endif
		                    System.Int32 0 = 0

		                    INSN_1819FC743:

		                    if ( == 0)
                                goto INSN_1819FC769
                            endif

		                    if ( == 0)
                                goto INSN_1819FC769
                            endif

		                    INSN_1819FC769:

		                    if ( == boolean11)
                                goto INSN_1819FC839
                            endif
		                    System.Int64 local154 = local4 * 232
		                    local88 += local154
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                    ulong local155 = 0

		                    System.Single avaragePlayerLevel = ProjectM.UI.GameplayHelper.GetAvaragePlayerLevel()

		                    ..ctor(local155) //(T value)

		                    INSN_1819FC839:

		                    if ( == 0)
                                goto INSN_1819FC908
                            endif
		                    System.Int64 local158 = local4 * 488
		                    local70 += local158
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    if ( != 0)
                                goto INSN_1819FC870
                            endif
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    System.Boolean boolean18 = ProjectM.ModifiableBool.op_Implicit()

		                    INSN_1819FC908:

		                    if ( <= 0)
                                goto INSN_1819FC99B
                            endif
		                    Unity.Collections.NativeArray`1<ProjectM.UI.CharacterHUDBinderSystem/EntityWithBloodRage> entitiesWithBloodRage = this.EntitiesWithBloodRage

		                    [instruction error - managed method being called is null]

		                    if (entitiesWithBloodRage != 0)
                                goto INSN_1819FC965
                            endif
		                    local4 += 1
		                    local4 += 12

		                    INSN_1819FC965:
		                    System.Int32 0 = 0

		                    ..ctor()

		                    INSN_1819FC99B:

		                    if ( <= 0)
                                goto INSN_1819FCA19
                            endif


