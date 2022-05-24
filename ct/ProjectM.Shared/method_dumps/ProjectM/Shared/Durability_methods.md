Type: Durability


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Durability
	System.Void ApplyDurabilityChangeByDamageDealt(ProjectM.EntityCategory targetCategory, System.Single damageDealt, System.Single modifier, System.Int32 unitLevel, System.Single gearLevel, System.Single reducedDurabilityOnResourceDamageFactor)

		if (Durability > 5)

		    if (Durability > 10)
		    else
		    else
		    endif
            

		    if (targetCategory == 0)
                goto INSN_183B6A132
            endif

		    if (targetCategory == 0)
                goto INSN_183B6A122
            endif

		    if (targetCategory != 1)
                goto INSN_183B6A137
            endif

		    INSN_183B6A122:
		    System.Single local11 =  * this.DealDamageTypeModifiers.ResourceDamageModifier

		    INSN_183B6A132:

		    INSN_183B6A137:
		    System.Single maxDurability = this.MaxDurability
		      = damageDealt * .

		    [instruction error - managed method being called is null]

		    if (constant18 != 0)
                goto INSN_183B6A19D
            endif

		    if (constant12 <= maxDurability)
                goto INSN_183B6A1A1
            endif

		    INSN_183B6A19D:

		    INSN_183B6A1A1:

		    System.Boolean isNaN = System.Single.IsNaN(maxDurability) //(Single f)
		    ulong local17 = 0

		    if (isNaN != False)
                goto INSN_183B6A1BD
            endif

		    if (local17 > maxDurability)
                goto INSN_183B6A1BD
            endif
		    this.Value = maxDurability

		    INSN_183B6A1BD:
		    this.Value = local17
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Durability
	System.Void ApplyDurabilityChangeByDamageTaken(System.Single damageTaken, System.Single modifier, System.Single maxHealth)
		System.Single maxDurability = this.MaxDurability
		  = damageTaken * .
		System.Single local6 = damageTaken * this.TakeDamageDurabilityLossFactor

		[instruction error - managed method being called is null]

		if (constant11 == 0)

		    if (constant5 > maxDurability)
		    endif
            
		endif
        

		[instruction error - managed method being called is null]
		ulong local8 = 0

		if (constant11 != 0)
            goto INSN_183B6A2C1
        endif

		if (local8 > constant5)
            goto INSN_183B6A2C1
        endif
		this.Value = constant5

		INSN_183B6A2C1:
		this.Value = local8
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Durability
	System.Void ApplyDurabilityChangeBySpellUsed(System.Single spellCost)
		System.Single maxDurability = this.MaxDurability

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (constant1 > maxDurability)
		    endif
            
		endif
        

		[instruction error - managed method being called is null]
		ulong local5 = 0

		if ( != 0)
            goto INSN_183B6A350
        endif

		if (local5 > constant1)
            goto INSN_183B6A350
        endif
		this.Value = constant1
		return

		INSN_183B6A350:
		this.Value = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Durability
	System.Single GetRepairCostModifier()
		System.Single maxDurability = this.MaxDurability
		return constant2
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Durability
	Unity.Collections.NativeList`1<ProjectM.ItemRepairBuffer> GetRepairCost(Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.BufferFromEntity`1<ProjectM.ItemRepairBuffer> getRepairCost, System.Single modifier, System.Boolean floorResult)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		  = prefabLookupMap.

		System.Boolean boolean = getRepairCost.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = getRepairCost.HasComponent(local6) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        System.Int32 length = .Length

		        if (length > 0)

		            ProjectM.ItemRepairBuffer item2 = .Item

		            if (constant25 != 0)
		            else
		            endif
                    

		            .Add()
		            local6 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        this.Value = local5
		        return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Durability
	Unity.Collections.NativeList`1<ProjectM.ItemRepairBuffer> GetRepairCost(Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.EntityManager entityManager)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		  = prefabLookupMap.

		System.Boolean boolean = entityManager.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.ItemRepairBuffer>()

		    if (boolean2 != False)
		          = prefabLookupMap.

		        System.Int32 length = .Length

		        if (length > 0)

		            ProjectM.ItemRepairBuffer item = .Item

		            .Add()
		            local4 += 1

		            System.Int32 length2 = .Length
		        endif
                
		    endif
            
		    this.Value = local3
		    return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Durability
	static System.Void .cctor()
		. = 1101004800
		return


