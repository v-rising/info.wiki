Type: ModifyUnitStats


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStats
	static ProjectM.ModifyUnitStats Create(Unity.Entities.SystemBase systemBase)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.UnitStats>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RadialDamageTarget> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.RadialDamageTarget>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Health>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Movement>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Energy> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Energy>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TakeDamageInSun> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.TakeDamageInSun>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Vision> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.Vision>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeLeech> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.LifeLeech>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity9.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.FloatModificationBuffer>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.IntModificationBuffer>()
		  = bufferFromEntity2.
		systemBase. = constant48
		systemBase. = m_Cache2
		systemBase. = constant48
		systemBase. = m_Cache2
		systemBase. = constant48
		systemBase. = m_Cache2
		systemBase. = constant48
		systemBase. = m_Cache2

		if (il2cppMethodInfo == 0)
		    systemBase. = constant48
		    systemBase.m_StatePtr = m_Cache2
		    systemBase. = constant48
		    systemBase. = m_Cache2
		    systemBase. = constant48
		    systemBase. = m_Cache2
		    systemBase. = constant48
		    return systemBase
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStats
	System.Void Apply(ProjectM.ModificationStructure modificationStruct, ProjectM.ModifyUnitStatBuff_DOTS& data, Unity.Entities.Entity source, Unity.Entities.Entity target)
		System.Int32 120 = 120
		System.Int32 96 = 96
		ulong local12 = 0

		if (constant32 <= 62)
		     += constant34

		    System.Boolean boolean = .HasComponent(local12) //(Entity entity)

		    if (boolean != False)

		        ProjectM.Health item = .Item
		        ProjectM.ModifiableFloat maxHealth = item.MaxHealth

		        [instruction error - managed method being called is null]
		        ProjectM.ModificationType modificationType = data.ModificationType

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		        System.Int32 local24 = modificationType.value__
		        Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStruct.ModificationReferences
		        ulong local26 = 0

		        ProjectM.ModificationId modificationId = .ApplyModification()
		        data.Id = modificationId
		        ulong local31 = 0

		        [instruction error - managed method being called is null]

		        .set_Item()

		        System.Boolean boolean2 = .HasComponent(local31) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.Movement item3 = .Item
		            ProjectM.ModificationType modificationType2 = data.ModificationType

		            Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		            System.Int32 local43 = modificationType2.value__
		            local22 = local35
		            ulong local44 = 0

		            ProjectM.ModificationId modificationId2 = .ApplyModification()
		            data.Id = modificationId2

		            .set_Item()

		            System.Boolean boolean3 = .HasComponent()

		            if (boolean3 != False)
		                ProjectM.ModificationType modificationType3 = data.ModificationType
		                this.AbilityBar = constant79
		                  = boolean3.
		                this.AbilityBar = constant66
		                  = boolean3.
		                this.AbilityBar = constant79
		                  = boolean3.
		                this.AbilityBar = constant66
		                  = boolean3.
		                this.AbilityBar = constant79
		                  = boolean3.
		                this.AbilityBar = constant66
		                  = boolean3.
		                this.AbilityBar = constant79
		                  = boolean3.
		                this.AbilityBar = constant79
		                  = boolean3.
		                this.AbilityBar = constant66
		                  = boolean3.
		                this.AbilityBar = constant79
		                  = boolean3.
		                this.AbilityBar = boolean3

		                Unity.Entities.DynamicBuffer`1<T> item5 = .Item
		                System.Int32 local54 = modificationType3.value__
		                local22 = local52
		                ulong local55 = 0

		                ProjectM.ModificationId modificationId3 = .ApplyModification()
		                data.Id = modificationId3
		                  = modificationId3.
		                  = modificationId3.
		                  = modificationId3.
		                  = modificationId3.
		                  = modificationId3.
		                  = modificationId3.
		                  = modificationId3.
		                  = modificationId3.
		                  = modificationId3.
		                  = modificationId3.

		                System.Boolean boolean4 = .HasComponent()

		                if (boolean4 != False)

		                    ProjectM.TakeDamageInSun item6 = .Item
		                    ProjectM.ModificationType modificationType4 = data.ModificationType
		                      = item6.

		                    Unity.Entities.DynamicBuffer`1<T> item7 = .Item
		                    System.Int32 local70 = modificationType4.value__
		                    local22 = local64
		                    ulong local71 = 0

		                    ProjectM.ModificationId modificationId4 = .ApplyModification()
		                    data.Id = modificationId4

		                    .set_Item()

		                    System.Boolean boolean5 = .HasComponent()

		                    if (boolean5 != False)

		                        ProjectM.Energy item8 = .Item
		                        ProjectM.ModificationType modificationType5 = data.ModificationType

		                        Unity.Entities.DynamicBuffer`1<T> item9 = .Item
		                        System.Int32 local83 = modificationType5.value__
		                        local22 = local80
		                        ulong local84 = 0
		                        Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences2 = modificationStruct.ModificationReferences

		                        ProjectM.ModificationId modificationId5 = .ApplyModification()
		                        data.Id = modificationId5

		                        .set_Item()

		                        System.Boolean boolean6 = .HasComponent()

		                        if (boolean6 != False)

		                            ProjectM.Energy item10 = .Item
		                            ProjectM.ModificationType modificationType6 = data.ModificationType

		                            Unity.Entities.DynamicBuffer`1<T> item11 = .Item
		                            System.Int32 local96 = modificationType6.value__
		                            local22 = local93
		                            ulong local97 = 0
		                            Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences3 = modificationStruct.ModificationReferences

		                            ProjectM.ModificationId modificationId6 = .ApplyModification()
		                            data.Id = modificationId6

		                            .set_Item()

		                            System.Boolean boolean7 = .HasComponent()

		                            if (boolean7 != False)

		                                ProjectM.Vision item12 = .Item
		                                ProjectM.ModificationType modificationType7 = data.ModificationType

		                                Unity.Entities.DynamicBuffer`1<T> item13 = .Item
		                                System.Int32 local108 = modificationType7.value__
		                                local22 = local106
		                                ulong local109 = 0
		                                Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences4 = modificationStruct.ModificationReferences

		                                ProjectM.ModificationId modificationId7 = .ApplyModification()
		                                data.Id = modificationId7

		                                .set_Item()

		                                System.Boolean boolean8 = .HasComponent()

		                                if (boolean8 != False)

		                                    ProjectM.LifeLeech item14 = .Item
		                                    System.Single _Value = item14.PhysicalLifeLeechFactor._Value

		                                    if (constant161 != 27)

		                                        if (constant161 != 28)

		                                            if (constant161 == 61)

		                                                Unity.Entities.DynamicBuffer`1<T> item15 = .Item
		                                                ulong local121 = 0
		                                            else

		                                                Unity.Entities.DynamicBuffer`1<T> item16 = .Item
		                                                ulong local126 = 0
		                                            else
		                                                ProjectM.ModificationType modificationType8 = data.ModificationType

		                                                Unity.Entities.DynamicBuffer`1<T> item17 = .Item
		                                                ulong local131 = 0
		                                            endif
                                                    
		                                            System.Int32 local133 = modificationType8.value__
		                                            local22 = local129

		                                            ProjectM.ModificationId modificationId8 = .ApplyModification()
		                                            data.Id = modificationId8
		                                        endif
                                                

		                                        .set_Item()

		                                        System.Boolean boolean9 = this.HasComponent()

		                                        if (boolean9 == False)
                                                    goto INSN_181D2D962
                                                endif
		                                        this.Energy = constant189
		                                          = boolean9.
		                                        this.Energy = _Value
		                                          = boolean9.
		                                        this.Energy = constant189
		                                          = boolean9.
		                                        this.Energy = _Value
		                                          = boolean9.
		                                        this.Energy = constant189
		                                          = boolean9.
		                                        this.Energy = _Value
		                                          = boolean9.
		                                        this.Energy = constant189
		                                          = boolean9.
		                                        this.Energy = _Value

		                                        if (boolean9 != False)
                                                    goto INSN_181D2CB00
                                                endif
		                                        this.Energy = constant190
		                                          = boolean9.
		                                        this.Energy = _Value
		                                          = boolean9.
		                                        this.Energy = constant190
		                                          = boolean9.
		                                        this.Energy = _Value
		                                          = boolean9.
		                                        this.Energy = constant190
		                                          = boolean9.
		                                        this.Energy = _Value
		                                          = boolean9.
		                                        this.Energy = boolean9

		                                        if (constant191 > 62)
                                                    goto INSN_181D2D8B2
                                                endif
		                                         += modificationType7

		                                        Unity.Entities.DynamicBuffer`1<T> item18 = .Item
		                                        ulong local144 = 0

		                                        Unity.Entities.DynamicBuffer`1<T> item19 = .Item
		                                        ulong local149 = 0

		                                        Unity.Entities.DynamicBuffer`1<T> item20 = .Item
		                                        ulong local154 = 0

		                                        Unity.Entities.DynamicBuffer`1<T> item21 = .Item
		                                        ulong local159 = 0

		                                        Unity.Entities.DynamicBuffer`1<T> item22 = .Item
		                                        ulong local164 = 0
		                                        ProjectM.ModificationType modificationType9 = data.ModificationType

		                                        Unity.Entities.DynamicBuffer`1<T> item23 = .Item
		                                        System.Int32 local169 = modificationType9.value__
		                                        ulong local170 = 0

		                                        ProjectM.ModificationId modificationId9 = .ApplyModification()
		                                        ProjectM.ModificationType modificationType10 = data.ModificationType

		                                        Unity.Entities.DynamicBuffer`1<T> item24 = .Item
		                                        System.Int32 local179 = modificationType10.value__
		                                        ulong local180 = 0

		                                        ProjectM.ModificationId modificationId10 = .ApplyModification()
		                                        ProjectM.ModificationType modificationType11 = data.ModificationType

		                                        Unity.Entities.DynamicBuffer`1<T> item25 = .Item
		                                        System.Int32 local189 = modificationType11.value__
		                                        ulong local190 = 0

		                                        ProjectM.ModificationId modificationId11 = .ApplyModification()
		                                        ProjectM.ModificationType modificationType12 = data.ModificationType

		                                        Unity.Entities.DynamicBuffer`1<T> item26 = .Item
		                                        System.Int32 local199 = modificationType12.value__
		                                        ulong local200 = 0

		                                        ProjectM.ModificationId modificationId12 = .ApplyModification()
		                                        ProjectM.ModificationType modificationType13 = data.ModificationType

		                                        Unity.Entities.DynamicBuffer`1<T> item27 = .Item
		                                        System.Int32 local209 = modificationType13.value__
		                                        ulong local210 = 0

		                                        ProjectM.ModificationId modificationId13 = .ApplyModification()

		                                        Unity.Entities.DynamicBuffer`1<T> item28 = .Item
		                                        ulong local219 = 0

		                                        Unity.Entities.DynamicBuffer`1<T> item29 = .Item
		                                        ulong local224 = 0

		                                        Unity.Entities.DynamicBuffer`1<T> item30 = .Item
		                                        ulong local229 = 0

		                                        Unity.Entities.DynamicBuffer`1<T> item31 = .Item
		                                        ulong local234 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifyUnitStats
	System.Void Remove(ProjectM.ModifyUnitStatBuff_DOTS& data, Unity.Entities.Entity target)
		ulong local3 = 0
		System.Int32 120 = 120
		System.Int32 96 = 96
		ulong local10 = 0

		if (constant32 <= 62)
		     += constant34

		    System.Boolean boolean = .HasComponent(target) //(Entity entity)

		    if (boolean == False)
                goto INSN_181D2F188
            endif

		    T item = .Item
		      = .
		      = .

		    [instruction error - managed method being called is null]
		    ProjectM.ModificationId modificationId = data.Id

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    System.Int32 local20 = modificationId.Id

		    System.Boolean boolean2 = .RemoveModification()

		    [instruction error - managed method being called is null]

		    .set_Item()

		    System.Boolean boolean3 = .HasComponent(target) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_181D2F188
            endif

		    T item3 = .Item
		    ProjectM.ModificationId modificationId2 = data.Id
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		    System.Int32 local32 = modificationId2.Id

		    System.Boolean boolean4 = .RemoveModification()

		    .set_Item()

		    System.Boolean boolean5 = .HasComponent(target) //(Entity entity)

		    if (boolean5 == False)
                goto INSN_181D2F188
            endif
		    ProjectM.ModificationId modificationId3 = data.Id
		    this.AbilityBar = constant75
		      = boolean5.
		    this.AbilityBar = constant42
		      = boolean5.
		    this.AbilityBar = constant75
		      = boolean5.
		    this.AbilityBar = constant42
		      = boolean5.
		    this.AbilityBar = constant75
		      = boolean5.
		    this.AbilityBar = constant42
		      = boolean5.
		    this.AbilityBar = constant75
		      = boolean5.
		    this.AbilityBar = constant75
		      = boolean5.
		    this.AbilityBar = constant42
		      = boolean5.
		    this.AbilityBar = constant75
		      = boolean5.
		    this.AbilityBar = boolean5

		    Unity.Entities.DynamicBuffer`1<T> item5 = .Item
		    System.Int32 local39 = modificationId3.Id

		    System.Boolean boolean6 = .RemoveModification()
		      = boolean6.
		    local39.m_value = constant80
		      = boolean6.
		    local39. = constant42
		      = boolean6.
		    local39. = constant80
		      = boolean6.
		    local39. = constant42
		      = boolean6.
		    local39. = constant80
		      = boolean6.
		    local39. = constant42
		      = boolean6.
		    local39. = constant80
		      = boolean6.
		    local39. = constant42
		      = boolean6.
		      = boolean6.
		    local39. = constant80
		    local39. = constant42
		    local39. = boolean6

		    System.Boolean boolean7 = .HasComponent(target) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_181D2F188
            endif

		    T item6 = .Item
		    ProjectM.ModificationId modificationId4 = data.Id
		      = .
		      = .
		      = .
		      = .
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item7 = .Item
		    System.Int32 local47 = modificationId4.Id

		    System.Boolean boolean8 = .RemoveModification()

		    .set_Item()

		    System.Boolean boolean9 = .HasComponent(target) //(Entity entity)

		    if (boolean9 == False)
                goto INSN_181D2F188
            endif

		    T item8 = .Item
		    ProjectM.ModificationId modificationId5 = data.Id
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item9 = .Item
		    System.Int32 local55 = modificationId5.Id

		    System.Boolean boolean10 = .RemoveModification()

		    .set_Item()

		    System.Boolean boolean11 = .HasComponent(target) //(Entity entity)

		    if (boolean11 == False)
                goto INSN_181D2F188
            endif

		    T item10 = .Item
		    ProjectM.ModificationId modificationId6 = data.Id
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item11 = .Item
		    System.Int32 local65 = modificationId6.Id

		    System.Boolean boolean12 = .RemoveModification()

		    .set_Item()

		    System.Boolean boolean13 = .HasComponent(target) //(Entity entity)

		    if (boolean13 == False)
                goto INSN_181D2F188
            endif

		    T item12 = .Item
		    ProjectM.ModificationId modificationId7 = data.Id

		    Unity.Entities.DynamicBuffer`1<T> item13 = .Item
		    System.Int32 local75 = modificationId7.Id

		    System.Boolean boolean14 = .RemoveModification()

		    .set_Item()

		    System.Boolean boolean15 = .HasComponent(target) //(Entity entity)

		    if (boolean15 == False)
                goto INSN_181D2F188
            endif

		    T item14 = .Item
		      = .

		    if (constant147 != 27)

		        if (constant147 == 28)

		            Unity.Entities.DynamicBuffer`1<T> item15 = .Item
		        else
		            ProjectM.ModificationId modificationId8 = data.Id

		            Unity.Entities.DynamicBuffer`1<T> item16 = .Item
		        endif
                
		        System.Int32 local86 = modificationId8.Id

		        System.Boolean boolean16 = .RemoveModification()
		    endif
            

		    .set_Item()

		    System.Boolean boolean17 = this.HasComponent(target) //(Entity entity)

		    if (boolean17 == False)
                goto INSN_181D2F188
            endif
		    this.Energy = constant165
		      = boolean17.
		    this.Energy = constant42
		      = boolean17.
		    this.Energy = constant165
		      = boolean17.
		    this.Energy = constant42
		      = boolean17.
		    this.Energy = constant165
		      = boolean17.
		    this.Energy = constant42
		      = boolean17.
		    this.Energy = constant165
		      = boolean17.
		    this.Energy = constant42

		    if (boolean17 != False)
                goto INSN_181D2E921
            endif
		    this.Energy = constant166
		      = boolean17.
		    this.Energy = constant42
		      = boolean17.
		    this.Energy = constant166
		      = boolean17.
		    this.Energy = constant42
		      = boolean17.
		    this.Energy = constant166
		      = boolean17.
		    this.Energy = constant42
		      = boolean17.
		    this.Energy = boolean17

		    if (constant167 > 62)
                goto INSN_181D2F0CB
            endif
		     += modificationId7

		    Unity.Entities.DynamicBuffer`1<T> item17 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item18 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item19 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item20 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item21 = .Item
		    ProjectM.ModificationId modificationId9 = data.Id

		    Unity.Entities.DynamicBuffer`1<T> item22 = .Item
		    System.Int32 local106 = modificationId9.Id

		    System.Boolean boolean18 = .RemoveModification()
		    ProjectM.ModificationId modificationId10 = data.Id

		    Unity.Entities.DynamicBuffer`1<T> item23 = .Item
		    System.Int32 local112 = modificationId10.Id

		    System.Boolean boolean19 = .RemoveModification()
		    ProjectM.ModificationId modificationId11 = data.Id

		    Unity.Entities.DynamicBuffer`1<T> item24 = .Item
		    System.Int32 local118 = modificationId11.Id

		    System.Boolean boolean20 = .RemoveModification()
		    ProjectM.ModificationId modificationId12 = data.Id

		    Unity.Entities.DynamicBuffer`1<T> item25 = .Item
		    System.Int32 local124 = modificationId12.Id

		    System.Boolean boolean21 = .RemoveModification()
		    ProjectM.ModificationId modificationId13 = data.Id

		    Unity.Entities.DynamicBuffer`1<T> item26 = .Item
		    System.Int32 local130 = modificationId13.Id

		    System.Boolean boolean22 = .RemoveModification()

		    Unity.Entities.DynamicBuffer`1<T> item27 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item28 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item29 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item30 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item31 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item32 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item33 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item34 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item35 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item36 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item37 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item38 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item39 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item40 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item41 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item42 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item43 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item44 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item45 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item46 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item47 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item48 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item49 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item50 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item51 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item52 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item53 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item54 = .Item
		    ProjectM.ModificationId modificationId14 = data.Id

		    Unity.Entities.DynamicBuffer`1<T> item55 = .Item
		    System.Int32 local192 = modificationId14.Id

		    System.Boolean boolean23 = .RemoveModification()

		    INSN_181D2F0CB:
		      = boolean23.
		      = boolean23.
		      = boolean23.
		      = boolean23.
		      = boolean23.
		      = boolean23.
		      = boolean23.

		    if (constant167 != 62)
                goto INSN_181D2F0E0
            endif
		      = boolean23.
		      = boolean23.
		      = boolean23.
		      = boolean23.
		      = boolean23.
		      = boolean23.
		endif
        
		ulong local195 = 0
		data.Id = local195

		INSN_181D2F188:
		return
		local10 += set_Item


