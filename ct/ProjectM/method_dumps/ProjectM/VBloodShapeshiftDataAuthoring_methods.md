Type: VBloodShapeshiftDataAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodShapeshiftDataAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.VBloodShapeshiftData>(entity, local7) //(Entity entity, T componentData)
		ProjectM.VBloodShapeshiftDataAuthoring[] skins = this.Skins

		if (skins != 0)

		    if (skins.Length != local6)

		        Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionDependencyElement> dynamicBuffer = .AddBuffer<ProjectM.ProgressionDependencyElement>()
		        ProjectM.VBloodShapeshiftDataAuthoring[] skins2 = this.Skins
		        System.Func`2<ProjectM.VBloodShapeshiftDataAuthoring,System.Boolean> <>9__2_0 = ProjectM.VBloodShapeshiftDataAuthoring/<>c.<>9__2_0

		        if (<>9__2_0 == 0)
		            ProjectM.VBloodShapeshiftDataAuthoring/<>c <>c = ProjectM.VBloodShapeshiftDataAuthoring/<>c.<>9
		            System.Func`2<ProjectM.VBloodShapeshiftDataAuthoring,System.Boolean> func = new System.Func`2<ProjectM.VBloodShapeshiftDataAuthoring,System.Boolean>()

		            func..ctor(<>c, {'<Convert>b__2_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 8
		            ProjectM.VBloodShapeshiftDataAuthoring/<>c.<>9 = func
		        endif
                

		        System.Collections.Generic.IEnumerable`1<ProjectM.VBloodShapeshiftDataAuthoring> iEnumerable = System.Linq.Enumerable.Where<ProjectM.VBloodShapeshiftDataAuthoring>(skins2, <>9__2_0) //(IEnumerable`1 source, Func`2 predicate)
		        System.Func`2<ProjectM.VBloodShapeshiftDataAuthoring,<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>> <>9__2_1 = ProjectM.VBloodShapeshiftDataAuthoring/<>c.<>9__2_1

		        if (<>9__2_1 != 0)
                    goto INSN_1826DDB22
                endif
		        ProjectM.VBloodShapeshiftDataAuthoring/<>c <>c2 = ProjectM.VBloodShapeshiftDataAuthoring/<>c.<>9
		        System.Func`2<ProjectM.VBloodShapeshiftDataAuthoring,<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>> func2 = new System.Func`2<ProjectM.VBloodShapeshiftDataAuthoring,<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>>()

		        func2..ctor(<>c2, {'<Convert>b__2_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 16
		        ProjectM.VBloodShapeshiftDataAuthoring/<>c.<>9 = func2

		        INSN_1826DDB22:

		        System.Collections.Generic.IEnumerable`1<ProjectM.VBloodShapeshiftDataAuthoring> iEnumerable2 = System.Linq.Enumerable.Select<ProjectM.VBloodShapeshiftDataAuthoring, <>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>>(iEnumerable, func2) //(IEnumerable`1 source, Func`2 selector)
		        System.Func`2<<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>,System.Boolean> <>9__2_2 = ProjectM.VBloodShapeshiftDataAuthoring/<>c.<>9__2_2

		        if (<>9__2_2 != 0)
                    goto INSN_1826DDBDD
                endif
		        ProjectM.VBloodShapeshiftDataAuthoring/<>c <>c3 = ProjectM.VBloodShapeshiftDataAuthoring/<>c.<>9
		        System.Func`2<<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>,System.Boolean> func3 = new System.Func`2<<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>,System.Boolean>()

		        func3..ctor(<>c3, {'<Convert>b__2_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 24
		        ProjectM.VBloodShapeshiftDataAuthoring/<>c.<>9 = func3

		        INSN_1826DDBDD:

		        System.Collections.Generic.IEnumerable`1<<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>> iEnumerable3 = System.Linq.Enumerable.Where<<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>>(iEnumerable2, func3) //(IEnumerable`1 source, Func`2 predicate)
		        System.Func`2<<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>,ProjectM.PrefabGUID> <>9__2_3 = ProjectM.VBloodShapeshiftDataAuthoring/<>c.<>9__2_3

		        if (<>9__2_3 != 0)
                    goto INSN_1826DDC98
                endif
		        ProjectM.VBloodShapeshiftDataAuthoring/<>c <>c4 = ProjectM.VBloodShapeshiftDataAuthoring/<>c.<>9
		        System.Func`2<<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>,ProjectM.PrefabGUID> func4 = new System.Func`2<<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>,ProjectM.PrefabGUID>()

		        func4..ctor(<>c4, {'<Convert>b__2_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 32
		        ProjectM.VBloodShapeshiftDataAuthoring/<>c.<>9 = func4

		        INSN_1826DDC98:

		        System.Collections.Generic.IEnumerable`1<<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>> iEnumerable4 = System.Linq.Enumerable.Select<<>f__AnonymousType1`2<ProjectM.VBloodShapeshiftDataAuthoring,ProjectM.PrefabGuidComponent>, ProjectM.PrefabGUID>(iEnumerable3, func4) //(IEnumerable`1 source, Func`2 selector)

		        if (local6 >= local29)
                    goto INSN_1826DDCFB
                endif
		        local6 += local6

		        if (local6 == local29)
                    goto INSN_1826DDDF6
                endif
		        local6 += 1

		        INSN_1826DDCFB:
		          = local6.

		        if (local6 < local31)
		            local6 += local6
		            local6 += 1
		        endif
                
		          = local6.

		        if (local6 == 0)
                    goto INSN_1826DDE41
                endif

		        if (local6 >= local33)
                    goto INSN_1826DDDC7
                endif
		        local6 += local6

		        if (local6 == local33)
                    goto INSN_1826DDE2A
                endif
		        local6 += 1

		        INSN_1826DDDC7:
		          = local6.

		        System.Int32 int32 = .Add(local6) //(T elem)
		    endwhile
            
		    goto INSN_1826DDF0B
            
		    local6 += local6
		    int32 += 312
		    int32 += constant117
		    local6 += local6
		    int32 += 312
		    int32 += constant117

		    INSN_1826DDE2A:
		    local6 += local6
		    int32 += 312
		    int32 += constant117

		    INSN_1826DDE41:
		    ulong local37 = 0

		    if (local6 == 0)
                goto INSN_1826DDEBD
            endif

		    if (local37 >= local38)
                goto INSN_1826DDEA6
            endif
		    local37 += local37
		    local37 += 1

		    INSN_1826DDEA6:
		      = local37.

		    INSN_1826DDEBD:

		    if (local36 != 0)
                goto INSN_1826DDF11
            endif
		    local6 += local6
		    local37 += 312
		    local37 += constant125
		endif
        
		ProjectM.Shared.UserContentFlags requiresUserContentFlags = this.RequiresUserContentFlags

		if (requiresUserContentFlags == 0)
            goto INSN_1826DDEFB
        endif

		System.Boolean boolean2 = .AddComponentData<ProjectM.ProgressionUserContentDependency>()

		INSN_1826DDEFB:
		return

		INSN_1826DDF0B:
		throw new System.NullReferenceException()

		INSN_1826DDF11:



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodShapeshiftDataAuthoring
	System.Void .ctor()

		base..ctor()
		return


