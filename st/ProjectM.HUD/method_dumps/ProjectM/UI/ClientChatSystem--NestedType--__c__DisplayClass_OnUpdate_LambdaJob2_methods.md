Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ChatMessageServerEvent& message)
		ulong local3 = 0
		ProjectM.Network.NetworkId fromUser = message.FromUser

		System.Boolean boolean = .TryGetUserCharacterName(fromUser, local3) //(NetworkId networkId, String& userName)
		string  = boolean == False ? "?" : ""
		ProjectM.Network.NetworkId fromUser2 = message.FromUser

		System.Boolean boolean2 = .Equals(fromUser2) //(NetworkId other)
		//UNKNOWN CLASS OFFSET READ HERE
		ProjectM.Network.ServerChatMessageType messageType = message.MessageType
		ulong local17 = 0

		System.String string = .MessageTypeString(messageType) //(ServerChatMessageType messageType)
		ProjectM.UI.ChatColorsAsset colors = this.colors

		if (boolean2 != False)

		    System.String selfNameHex = colors.SelfNameHex
		else

		    System.String othersNameHex = colors.OthersNameHex
		endif
        
		colors.WhisperText.b = 
		colors.WhisperText.b = 
		colors.WhisperText.b = 
		colors.WhisperText.b = 
		colors.WhisperText.b = 
		colors.WhisperText.b = 
		colors.WhisperText.b = 
		colors.WhisperText.b = 

		if (colors == 0)
		    ProjectM.Network.NetworkId fromUser3 = message.FromUser

		    System.Boolean boolean3 = .TryGetUser(fromUser3, local17) //(NetworkId networkId, User& user)

		    if (boolean3 == False)
                goto INSN_18059DAF0
            endif
		    ProjectM.UI.ChatColorsAsset colors2 = this.colors

		    System.String adminNameHex = colors2.AdminNameHex

		    System.String string2 = System.String.Concat("[Admin] ", local12) //(String str0, String str1)

		    INSN_18059DAF0:

		    System.String string3 = .ToString()

		    System.String string4 = .FilterText()

		    System.String string5 = .FilterText()
		    ProjectM.Network.ServerChatMessageType messageType2 = message.MessageType

		    if (messageType2 == 5)
                goto INSN_18059E27A
            endif

		    if (messageType2 == 6)
                goto INSN_18059E26A
            endif

		    if (messageType2 == 4)
                goto INSN_18059DDB8
            endif
		    System.Int64 local42 = 9
		    System.String[] local43 = new System.String[9]

		    if ("[" == 0)
                goto INSN_18059DBB9
            endif

		    if ("[" == 0)
                goto INSN_18059E63E
            endif

		    INSN_18059DBB9:
		    local43[0] = "["

		    if (string == 0)
                goto INSN_18059DBEE
            endif

		    if ("[" == 0)
                goto INSN_18059E65E
            endif

		    INSN_18059DBEE:
		    local43[1] = string

		    if ("] <color=#" == 0)
                goto INSN_18059DC32
            endif

		    if ("] <color=#" == 0)
                goto INSN_18059E67E
            endif

		    INSN_18059DC32:
		    local43[2] = "] <color=#"

		    if (adminNameHex == 0)
                goto INSN_18059DC68
            endif

		    if ("] <color=#" == 0)
                goto INSN_18059E69E
            endif

		    INSN_18059DC68:
		    local43[3] = adminNameHex

		    if (">" == 0)
                goto INSN_18059DCAC
            endif

		    if (">" == 0)
                goto INSN_18059E6BE
            endif

		    INSN_18059DCAC:
		    local43[4] = ">"

		    if (string5 == 0)
                goto INSN_18059DCE7
            endif

		    if (">" == 0)
                goto INSN_18059E6DE
            endif

		    INSN_18059DCE7:
		    local43[5] = string5

		    if ("</color> <noparse>" == 0)
                goto INSN_18059DD2B
            endif

		    if ("</color> <noparse>" == 0)
                goto INSN_18059E6FE
            endif

		    INSN_18059DD2B:
		    local43[6] = "</color> <noparse>"

		    if (string4 == 0)
                goto INSN_18059DD61
            endif

		    if ("</color> <noparse>" == 0)
                goto INSN_18059E71E
            endif

		    INSN_18059DD61:
		    local43[7] = string4

		    if ("</noparse>" == 0)
                goto INSN_18059DDA5
            endif

		    if ("</noparse>" == 0)
                goto INSN_18059E73E
            endif

		    INSN_18059DDA5:

		    INSN_18059DDB8:
		    System.String local44 = local43[61]

		    [instruction error - managed method being called is null]

		    if ("</noparse>" != 0)
                goto INSN_18059DF81
            endif
		    System.Int64 local47 = 9
		    System.String[] local48 = new System.String[9]
		    local48[0] = "["
		    local48[1] = string
		    local48[2] = "] <color=#"
		    local48[3] = adminNameHex
		    local48[4] = ">"
		    local48[5] = string5
		    local48[6] = "</color> <noparse>"
		    local48[7] = string4

		    INSN_18059DF81:
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.String local49 = local48[32]
		    System.Int64 local50 = 1
		    StunLocalization.LocalizedKeyValue[] local51 = new StunLocalization.LocalizedKeyValue[1]
		    System.Int64 local52 = 5
		    System.String[] local53 = new System.String[5]
		    local53[0] = "<color=#"
		    local53[1] = adminNameHex
		    local53[2] = ">"
		    local53[3] = string5
		    local53[4] = "</color>"

		    System.String string6 = System.String.Concat(local53) //(String[] values)

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create(local53, "name") //(String key, String value)
		    local53[0] = constant163
		    local53[0] = local59
		    System.String format = localizedKeyValue.FloatValue.Format
		    local53[0] = format
		    local53[0] = local61

		    System.Boolean boolean4 = .Set()
		    System.Int64 local64 = 7
		    System.String[] local65 = new System.String[7]
		    local65[0] = "["
		    local65[1] = string
		    local65[2] = "] "
		    local65[3] = string
		    local65[4] = " <noparse>"
		    local65[5] = string4
		    local65[6] = "</noparse>"

		    System.String string7 = System.String.Concat(local65) //(String[] values)

		    INSN_18059E26A:

		    INSN_18059E27A:

		    System.String string8 = System.String.Concat("[", string, "] ", string4) //(String str0, String str1, String str2, String str3)

		    if (this.showTimeStamp == local3)
                goto INSN_18059E2C3
            endif
		    System.String timeStamp = this.timeStamp

		    System.String string9 = System.String.Concat("[", timeStamp, "] ", string8) //(String str0, String str1, String str2, String str3)

		    INSN_18059E2C3:

		    if ( != 7)
                goto INSN_18059E542
            endif
		      = string9.

		    System.Boolean boolean5 = .TryGetCharacter()

		    if (boolean5 == False)
                goto INSN_18059E542
            endif

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Boolean boolean6 = .HasComponent<Unity.Transforms.Translation>(local3) //(Entity entity)

		    if (boolean6 == False)
                goto INSN_18059E542
            endif

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.CheckOnScreen>()

		    if (boolean7 == False)
                goto INSN_18059E542
            endif

		    if (boolean7 == False)
                goto INSN_18059E542
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		      = boolean7.
		      = local3.

		    Unity.Entities.EntityManager entityManager3 = .EntityManager
		    //UNKNOWN CLASS OFFSET READ HERE

		    Unity.Entities.Entity sCTCollection = .SCTCollection

		    ProjectM.SCTTypeCollection componentData = .GetComponentData<ProjectM.SCTTypeCollection>()
		    ProjectM.PrefabGUID generic_Type = componentData.Generic_Type

		    Unity.Entities.EntityManager entityManager4 = .EntityManager
		    //UNKNOWN CLASS OFFSET READ HERE

		    Unity.Entities.Entity scrollingCombatTextEventPrefab = .ScrollingCombatTextEventPrefab

		    System.String string10 = System.String.Concat("<noparse>", string4, "</noparse>") //(String str0, String str1, String str2)

		    Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit("<noparse>") //(String b)
		    ulong local93 = 0
		      = fixedString512.
		    format. = constant226
		    format. = generic_Type
		    format. = constant226
		    format. = generic_Type
		    format. = constant226
		    format. = generic_Type
		    format. = constant226
		    format. = generic_Type

		    if (constant219 != 0)
                goto INSN_18059E4B0
            endif
		    ulong local96 = 0

		    Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.CreateLocal()

		    INSN_18059E542:
		    ProjectM.UI.ChatEntry chatEntry = new ProjectM.UI.ChatEntry()

		    chatEntry..ctor()
		    chatEntry.Timestamp = constant234
		      = chatEntry.
		    chatEntry.MessageType = constant234
		      = chatEntry.
		    chatEntry.From = constant234
		    chatEntry.FromType = local3
		    chatEntry.MessageText = string4
		    chatEntry.FullText = string9

		    scrollingCombatTextEventPrefab.Add(chatEntry) //(T item)
		    . = 1

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    .DestroyEntity(entity) //(Entity entity)
		    return
		    throw new System.NullReferenceException()

		    INSN_18059E63E:

		    INSN_18059E65E:

		    INSN_18059E67E:

		    INSN_18059E69E:

		    INSN_18059E6BE:

		    INSN_18059E6DE:

		    INSN_18059E6FE:

		    INSN_18059E71E:

		    INSN_18059E73E:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.UI.ClientChatSystem/<>c__DisplayClass24_0 displayClass)
		ProjectM.UI.ClientChatSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.Network.NetworkId localUserNetworkId = displayClass.localUserNetworkId
		this.localUserNetworkId = localUserNetworkId
		ProjectM.UI.ChatColorsAsset colors = displayClass.colors
		this.colors = colors
		ProjectM.UI.TextFilterer textFilterer = displayClass.textFilterer
		this.textFilterer = textFilterer
		System.Boolean showTimeStamp = displayClass.showTimeStamp
		this.showTimeStamp = showTimeStamp
		System.String timeStamp = displayClass.timeStamp
		this.timeStamp = timeStamp
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.UI.ClientChatSystem/<>c__DisplayClass24_0 displayClass)
		displayClass.<>4__this = constant1
		ProjectM.Network.NetworkId localUserNetworkId = this.localUserNetworkId
		displayClass.localUserNetworkId = localUserNetworkId
		ProjectM.UI.ChatColorsAsset colors = this.colors
		displayClass.colors = colors
		ProjectM.UI.TextFilterer textFilterer = this.textFilterer
		displayClass.textFilterer = textFilterer
		System.Boolean showTimeStamp = this.showTimeStamp
		displayClass.showTimeStamp = showTimeStamp
		System.String timeStamp = this.timeStamp
		displayClass.timeStamp = timeStamp
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob2.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.UI.ClientChatSystem componentSystem, ProjectM.UI.ClientChatSystem/<>c__DisplayClass24_0 displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass24_0 displayClass)
		return


