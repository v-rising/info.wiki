Type: DefaultUnlockedProgressionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultUnlockedProgressionAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent>> defaultUnlockedProgressionAbilities = this.DefaultUnlockedProgressionAbilities
		ulong local6 = 0
		System.Int32 32 = 32

		if ( > local6)

		    Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockAbilityBuffer> dynamicBuffer = .AddBuffer<ProjectM.TechUnlockAbilityBuffer>()
		    System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent>> defaultUnlockedProgressionAbilities2 = this.DefaultUnlockedProgressionAbilities

		    if (local6 < )
		        ulong local10 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = defaultUnlockedProgressionAbilities2._items
		         local12 = _items[]

		        [instruction error - managed method being called is null]

		        System.Int32 int32 = .Add()
		        System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent>> defaultUnlockedProgressionAbilities3 = this.DefaultUnlockedProgressionAbilities
		        local6 += 1
		         += 8

		        if (defaultUnlockedProgressionAbilities3 == 0)
		        endwhile
                
		        goto INSN_1849C24D4
                
		    else
		        System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent>> defaultUnlockedProgressionShapeshifts = this.DefaultUnlockedProgressionShapeshifts

		        if ( > local6)

		            Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookShapeshiftElement> dynamicBuffer2 = .AddBuffer<ProjectM.ProgressionBookShapeshiftElement>()
		            System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent>> defaultUnlockedProgressionShapeshifts2 = this.DefaultUnlockedProgressionShapeshifts

		            while (local6 < )
		                ulong local20 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items2 = defaultUnlockedProgressionShapeshifts2._items
		                 local22 = _items2[]

		                [instruction error - managed method being called is null]

		                System.Int32 int322 = .Add()
		                System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.AbilityGroupComponent>> defaultUnlockedProgressionShapeshifts3 = this.DefaultUnlockedProgressionShapeshifts
		                local6 += 1
		                 += 8
		            endwhile
                    
		            return
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultUnlockedProgressionAuthoring
	System.Void .ctor()

		base..ctor()
		return


