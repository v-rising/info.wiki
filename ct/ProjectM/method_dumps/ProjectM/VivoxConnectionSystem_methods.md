Type: VivoxConnectionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.ServerVoipSettings serverVoipSettings = ProjectM.SettingsManager.ServerVoipSettings
		System.String vOIPIssuer = serverVoipSettings.VOIPIssuer
		this.Issuer = vOIPIssuer
		ulong local4 = 0

		ProjectM.ServerVoipSettings serverVoipSettings2 = ProjectM.SettingsManager.ServerVoipSettings
		System.String vOIPSecret = serverVoipSettings2.VOIPSecret
		this.Secret = vOIPSecret
		ulong local7 = 0

		ProjectM.ServerVoipSettings serverVoipSettings3 = ProjectM.SettingsManager.ServerVoipSettings
		System.String vOIPAppUserId = serverVoipSettings3.VOIPAppUserId
		this.AppUserId = vOIPAppUserId
		ulong local10 = 0

		ProjectM.ServerVoipSettings serverVoipSettings4 = ProjectM.SettingsManager.ServerVoipSettings
		System.String vOIPAppUserPwd = serverVoipSettings4.VOIPAppUserPwd
		this.AppUserPwd = vOIPAppUserPwd
		ulong local13 = 0

		ProjectM.ServerVoipSettings serverVoipSettings5 = ProjectM.SettingsManager.ServerVoipSettings
		System.String vOIPVivoxDomain = serverVoipSettings5.VOIPVivoxDomain
		this.VivoxDomain = vOIPVivoxDomain
		ulong local16 = 0

		ProjectM.ServerVoipSettings serverVoipSettings6 = ProjectM.SettingsManager.ServerVoipSettings
		System.Boolean vOIPEnabled = serverVoipSettings6.VOIPEnabled
		ulong local19 = 0
		this.VOIPEnabled = vOIPEnabled

		ProjectM.ServerVoipSettings serverVoipSettings7 = ProjectM.SettingsManager.ServerVoipSettings
		System.String vOIPAPIEndpoint = serverVoipSettings7.VOIPAPIEndpoint
		this.APIEndpoint = vOIPAPIEndpoint
		ulong local22 = 0

		ProjectM.ServerVoipSettings serverVoipSettings8 = ProjectM.SettingsManager.ServerVoipSettings
		ulong local25 = 0

		ProjectM.ServerVoipSettings serverVoipSettings9 = ProjectM.SettingsManager.ServerVoipSettings
		ulong local28 = 0

		ProjectM.ServerVoipSettings serverVoipSettings10 = ProjectM.SettingsManager.ServerVoipSettings
		VivoxUnity.Channel3DProperties channel3DProperties = new VivoxUnity.Channel3DProperties()

		channel3DProperties..ctor()
		this.VoiceProperties = channel3DProperties
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		if (this.VOIPEnabled == local1)

		    this.RejectClientLoginMessages()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob2_entityQuery = this.<>OnUpdate_LambdaJob2_entityQuery
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob2_profilerMarker = this.<>OnUpdate_LambdaJob2_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute(this, <>OnUpdate_LambdaJob2_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant24 != 0)
                goto INSN_182721030
            endif
		else
		    ProjectM.VivoxConnectionState _State = this._State

		    if (_State != 0)

		        if (_State != 0)

		            if (_State == 0)
                        goto INSN_182720A77
                    endif

		            if (_State != 1)
                        goto INSN_182720A77
                    endif

		            this.HandleClientLoginMessages()
		        else
		            UnityEngine.Networking.UnityWebRequest _WebRequest = this._WebRequest

		            UnityEngine.Networking.UnityWebRequest/Result result = _WebRequest.result
		            UnityEngine.Networking.UnityWebRequest _WebRequest2 = this._WebRequest

		            if (result != 1)

		                UnityEngine.Networking.UnityWebRequest/Result result2 = _WebRequest2.result

		                if (result2 != 2)
		                    UnityEngine.Networking.UnityWebRequest _WebRequest3 = this._WebRequest

		                    UnityEngine.Networking.UnityWebRequest/Result result3 = _WebRequest3.result

		                    if (result3 != 4)
		                        UnityEngine.Networking.UnityWebRequest _WebRequest4 = this._WebRequest

		                        UnityEngine.Networking.UnityWebRequest/Result result4 = _WebRequest4.result

		                        if (result4 != 3)
                                    goto INSN_182720A2E
                                endif
		                    endif
                            

		                    if (this.IsLoggingEnabled == local2)
                                goto INSN_182720A2B
                            endif
		                    UnityEngine.Networking.UnityWebRequest _WebRequest5 = this._WebRequest

		                    UnityEngine.Networking.UnityWebRequest/Result result5 = _WebRequest5.result

		                    System.String string = System.String.Format("Vivox - S2S Auth Token Failed -> None | State = {0}", result5) //(String format, Object arg0)

		                    UnityEngine.Debug.Log(string) //(Object message)

		                    INSN_182720A2B:
		                    this._State = local2

		                    INSN_182720A2E:
		                    UnityEngine.Networking.UnityWebRequest _WebRequest6 = this._WebRequest

		                    UnityEngine.Networking.UnityWebRequest/Result result6 = _WebRequest6.result

		                    if (result6 != 0)
                                goto INSN_182720A77
                            endif

		                    if (this.IsLoggingEnabled == local2)
                                goto INSN_182720A77
                            endif

		                    UnityEngine.Debug.Log("Vivox - Req InProgress") //(Object message)

		                    INSN_182720A77:
		                else

		                    UnityEngine.Networking.DownloadHandler downloadHandler = _WebRequest2.downloadHandler

		                    System.Boolean isDone = downloadHandler.isDone

		                    if (isDone != False)
		                        UnityEngine.Networking.UnityWebRequest _WebRequest7 = this._WebRequest

		                        UnityEngine.Networking.DownloadHandler downloadHandler2 = _WebRequest7.downloadHandler

		                        System.String text = downloadHandler2.text
		                        this._ServerToken = text
		                        this._State = 3
		                        System.String _ServerToken = this._ServerToken

		                        this.ParseXmlResponse(_ServerToken) //(String xmlData)

		                        if (this.IsLoggingEnabled != local2)

		                            UnityEngine.Debug.Log("Vivox - S2S Auth Token OK") //(Object message)

		                            if (this.IsLoggingEnabled != local2)
		                                UnityEngine.Networking.UnityWebRequest _WebRequest8 = this._WebRequest

		                                UnityEngine.Networking.UnityWebRequest/Result result7 = _WebRequest8.result
		                                System.String _ServerToken2 = this._ServerToken

		                                System.String string2 = System.String.Format("Vivox - S2S TokenS {0} TokenInside {1}", result7, _ServerToken2) //(String format, Object arg0, Object arg1)

		                                UnityEngine.Debug.Log(string2) //(Object message)
		                            endif
                                    
		                            System.Int64 local59 = 5
		                            System.String[] local60 = new System.String[5]
		                            System.String aPIEndpoint = this.APIEndpoint

		                            if (aPIEndpoint == 0)
                                        goto INSN_182720BE6
                                    endif

		                            if (local60 == 0)
                                        goto INSN_18272107D
                                    endif

		                            INSN_182720BE6:
		                            local60[0] = aPIEndpoint

		                            if ("/viv_signin.php?userid=" == 0)
                                        goto INSN_182720C29
                                    endif

		                            if ("/viv_signin.php?userid=" == 0)
                                        goto INSN_18272109D
                                    endif

		                            INSN_182720C29:
		                            local60[1] = "/viv_signin.php?userid="
		                            System.String appUserId = this.AppUserId

		                            if (appUserId == 0)
                                        goto INSN_182720C63
                                    endif

		                            if ("/viv_signin.php?userid=" == 0)
                                        goto INSN_1827210BD
                                    endif

		                            INSN_182720C63:
		                            local60[2] = appUserId

		                            if ("&pwd=" == 0)
                                        goto INSN_182720CA7
                                    endif

		                            if ("&pwd=" == 0)
                                        goto INSN_1827210DD
                                    endif

		                            INSN_182720CA7:
		                            local60[3] = "&pwd="
		                            System.String appUserPwd = this.AppUserPwd

		                            if (appUserPwd == 0)
                                        goto INSN_182720CE1
                                    endif

		                            if ("&pwd=" == 0)
                                        goto INSN_1827210FD
                                    endif

		                            INSN_182720CE1:
		                            local60[4] = appUserPwd

		                            System.String string3 = System.String.Concat(local60) //(String[] values)
		                            this._RequestUri = string3

		                            if (this.IsLoggingEnabled == local2)
                                        goto INSN_182720D57
                                    endif
		                            System.String _RequestUri = this._RequestUri

		                            System.String string4 = System.String.Concat("Vivox Request URI ", _RequestUri) //(String str0, String str1)

		                            UnityEngine.Debug.Log(string4) //(Object message)

		                            INSN_182720D57:
		                            System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<System.String,System.String>> list = new System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<System.String,System.String>>()

		                            list..ctor()
		                            UnityEngine.WWWForm wWWForm = new UnityEngine.WWWForm()

		                            wWWForm..ctor()
		                            System.String _RequestUri2 = this._RequestUri

		                            UnityEngine.Networking.UnityWebRequest unityWebRequest = UnityEngine.Networking.UnityWebRequest.Post(_RequestUri2, wWWForm) //(String uri, WWWForm formData)
		                            this._WebRequest = unityWebRequest
		                            UnityEngine.Networking.UnityWebRequest _WebRequest9 = this._WebRequest

		                            UnityEngine.Networking.UnityWebRequestAsyncOperation unityWebRequestAsyncOperation = _WebRequest9.SendWebRequest()
		                            System.Int64 local79 = 1
		                            this._State = local79

		                            if (this.IsLoggingEnabled == local2)
                                        goto INSN_182720DF7
                                    endif

		                            UnityEngine.Debug.Log("Vivox - S2S Requested Auth Token") //(Object message)
		                        endif
                                

		                        Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		                        Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		                        Unity.Core.TimeData time = base.Time
		                        System.Single deltaTime = time.DeltaTime

		                        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		                        ulong local90 = 0

		                        .ScheduleTimeInitialize()

		                        base.CompleteDependency()
		                        Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		                        ulong local94 = 0

		                        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		                        if (jobCompilerEnabled == False)
                                    goto INSN_182720EBF
                                endif
		                         += 8

		                        INSN_182720EBF:
		                        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		                        Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		                        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		                        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(local90, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		                        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local90) //(IntPtr markerPtr)

		                        if (constant128 != 0)
                                    goto INSN_18272111D
                                endif

		                        if (local79 == 0)
                                    goto INSN_182720F44
                                endif
		                        System.UInt32 local101 = local79 - 1

		                        INSN_182720F44:

		                        .WriteToDisplayClass()

		                        [instruction error - managed method being called is null]

		                        .CompleteDependency()

		                        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		                        .Execute()

		                        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		                        if (constant138 != 0)
                                    goto INSN_182721128
                                endif
		                    endif
                            
		                    return

		                    INSN_182721030:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static System.Int32 SecondsSinceUnixEpochPlusDuration(System.Nullable`1<System.TimeSpan> duration)
		ulong local1 = 0

		System.DateTime utcNow = System.DateTime.UtcNow
		System.DateTime unixEpoch = ProjectM.VivoxConnectionSystem.UnixEpoch

		System.TimeSpan timeSpan = .Subtract(unixEpoch) //(DateTime value)

		if ( != 0)

		    System.TimeSpan value = duration.Value

		    System.TimeSpan timeSpan2 = .Add(value) //(TimeSpan ts)
		endif
        

		System.Double totalSeconds = .TotalSeconds
		return timeSpan



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	System.Void HandleClientLoginMessages()
		. = 18446744073709551614

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>HandleClientLoginMessages_LambdaJob0_entityQuery = this.<>HandleClientLoginMessages_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>HandleClientLoginMessages_LambdaJob0_profilerMarker = this.<>HandleClientLoginMessages_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>HandleClientLoginMessages_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant5 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	System.Void RejectClientLoginMessages()
		. = 18446744073709551614

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>RejectClientLoginMessages_LambdaJob0_entityQuery = this.<>RejectClientLoginMessages_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>RejectClientLoginMessages_LambdaJob0_profilerMarker = this.<>RejectClientLoginMessages_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>RejectClientLoginMessages_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant5 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static System.String vxGenerateLoginToken(System.String key, System.String issuer, System.Int32 exp, System.String vxa, System.Int32 vxi, System.String f)
		ProjectM.VivoxConnectionSystem/Claims claims = new ProjectM.VivoxConnectionSystem/Claims()

		claims..ctor()
		claims.iss = issuer
		claims.vxa = vxa
		claims.exp = exp
		claims.f = 0
		claims.vxi = 0
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()

		System.String string = ProjectM.VivoxConnectionSystem.Base64URLEncode("{}") //(String plainText)

		list.Add(string) //(T item)

		System.String string2 = UnityEngine.JsonUtility.ToJson(claims) //(Object obj)

		System.String string3 = ProjectM.VivoxConnectionSystem.Base64URLEncode(string2) //(String plainText)

		list.Add(string3) //(T item)

		System.String string4 = System.String.Join(".", list) //(String separator, IEnumerable`1 values)

		System.String string5 = ProjectM.VivoxConnectionSystem.SHA256Hash(key, string4) //(String secret, String message)

		list.Add(string5) //(T item)

		System.String string6 = System.String.Join(".", list) //(String separator, IEnumerable`1 values)
		return string6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static System.String vxGenerateJoinToken(System.String key, System.String issuer, System.Int32 exp, System.String vxa, System.Int32 vxi, System.String f, System.String t)
		ProjectM.VivoxConnectionSystem/JoinClaims joinClaims = new ProjectM.VivoxConnectionSystem/JoinClaims()

		joinClaims..ctor()
		joinClaims.iss = issuer
		joinClaims.vxa = vxa
		joinClaims.exp = exp
		joinClaims.f = 0
		joinClaims.vxi = 0
		joinClaims.t = 0
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()

		System.String string = ProjectM.VivoxConnectionSystem.Base64URLEncode("{}") //(String plainText)

		list.Add(string) //(T item)

		System.String string2 = UnityEngine.JsonUtility.ToJson(joinClaims) //(Object obj)

		System.String string3 = ProjectM.VivoxConnectionSystem.Base64URLEncode(string2) //(String plainText)

		list.Add(string3) //(T item)

		System.String string4 = System.String.Join(".", list) //(String separator, IEnumerable`1 values)

		System.String string5 = ProjectM.VivoxConnectionSystem.SHA256Hash(key, string4) //(String secret, String message)

		list.Add(string5) //(T item)

		System.String string6 = System.String.Join(".", list) //(String separator, IEnumerable`1 values)
		return string6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	System.Void ParseXmlResponse(System.String xmlData)
		System.Xml.NameTable nameTable = new System.Xml.NameTable()

		nameTable..ctor()
		System.Xml.XmlNamespaceManager xmlNamespaceManager = new System.Xml.XmlNamespaceManager()

		xmlNamespaceManager..ctor(nameTable) //(XmlNameTable nameTable)

		xmlNamespaceManager.AddNamespace("ns", "http://www.vivox.com") //(String prefix, String uri)
		System.Xml.XmlDocument xmlDocument = new System.Xml.XmlDocument()

		xmlDocument..ctor()
		System.IO.StringReader stringReader = new System.IO.StringReader()

		stringReader..ctor(xmlData) //(String s)

		xmlDocument.Load(stringReader) //(TextReader txtReader)

		System.Xml.XmlNode xmlNode = xmlDocument.SelectSingleNode("//ns:response/ns:level0/ns:body", xmlNamespaceManager) //(String xpath, XmlNamespaceManager nsmgr)

		System.Xml.XmlElement item = xmlNode.Item

		System.String innerText = item.InnerText
		this._XmlResponse = innerText

		System.Xml.XmlElement item2 = xmlNode.Item

		System.String innerText2 = item2.InnerText
		this._XmlResponse.loginname = innerText2

		System.Xml.XmlElement item3 = xmlNode.Item

		System.String innerText3 = item3.InnerText
		this._XmlResponse.sip_acct = innerText3

		System.Xml.XmlElement item4 = xmlNode.Item

		System.String innerText4 = item4.InnerText
		this._XmlResponse.sip_uri = innerText4
		System.String[] local20 = new System.String[8]

		if ("Vivox - XML Resp " != 0)

		    if ("Vivox - XML Resp " == 0)
                goto INSN_1827216A3
            endif
		endif
        
		local20[0] = "Vivox - XML Resp "
		ProjectM.VivoxXmlResponse _XmlResponse = this._XmlResponse

		if (_XmlResponse == 0)
            goto INSN_1827214B6
        endif

		if ("Vivox - XML Resp " == 0)
            goto INSN_1827216C3
        endif

		INSN_1827214B6:
		local20[1] = _XmlResponse

		if (" | " == 0)
            goto INSN_1827214FA
        endif

		if (" | " == 0)
            goto INSN_1827216E3
        endif

		INSN_1827214FA:
		local20[2] = " | "
		System.String loginname = this._XmlResponse.loginname

		if (loginname == 0)
            goto INSN_182721537
        endif

		if (" | " == 0)
            goto INSN_182721703
        endif

		INSN_182721537:
		local20[3] = loginname

		if (" | " == 0)
            goto INSN_18272157B
        endif

		if (" | " == 0)
            goto INSN_182721723
        endif

		INSN_18272157B:
		local20[4] = " | "
		System.String sip_acct = this._XmlResponse.sip_acct

		if (sip_acct == 0)
            goto INSN_1827215B8
        endif

		if (" | " == 0)
            goto INSN_182721743
        endif

		INSN_1827215B8:
		local20[5] = sip_acct

		if (" | " == 0)
            goto INSN_1827215FC
        endif

		if (" | " == 0)
            goto INSN_182721763
        endif

		INSN_1827215FC:
		local20[6] = " | "
		System.String sip_uri = this._XmlResponse.sip_uri

		if (sip_uri == 0)
            goto INSN_182721639
        endif

		if (" | " == 0)
            goto INSN_182721783
        endif

		INSN_182721639:
		local20[7] = sip_uri

		System.String string = System.String.Concat(local20) //(String[] values)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_1827216A3:

		INSN_1827216C3:

		INSN_1827216E3:

		INSN_182721703:

		INSN_182721723:

		INSN_182721743:

		INSN_182721763:

		INSN_182721783:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static System.String Base64URLEncode(System.String plainText)
		ulong local1 = 0

		System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		System.Byte[] bytes = uTF8.GetBytes(plainText) //(String s)

		System.String string = System.Convert.ToBase64String(bytes) //(Byte[] inArray)
		System.Char[] local6 = new System.Char[1]
		local6[0] = 61

		System.String string2 = string.TrimEnd(local6) //(Char[] trimChars)

		System.String string3 = string2.Replace("+", "-") //(String oldValue, String newValue)

		System.String string4 = string3.Replace("/", "_") //(String oldValue, String newValue)
		return string4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static System.String SHA256Hash(System.String secret, System.String message)
		ulong local3 = 0
		System.Text.ASCIIEncoding aSCIIEncoding = new System.Text.ASCIIEncoding()

		aSCIIEncoding..ctor()

		System.Byte[] bytes = aSCIIEncoding.GetBytes(secret) //(String s)

		System.Byte[] bytes2 = aSCIIEncoding.GetBytes(message) //(String s)
		System.Security.Cryptography.HMACSHA256 hMACSHA256 = new System.Security.Cryptography.HMACSHA256()

		hMACSHA256..ctor(bytes) //(Byte[] key)

		System.Byte[] byteArray = hMACSHA256.ComputeHash(bytes2) //(Byte[] buffer)

		System.String string = System.Convert.ToBase64String(byteArray) //(Byte[] inArray)
		System.Char[] local14 = new System.Char[1]
		local14[0] = 61

		System.String string2 = string.TrimEnd(local14) //(Char[] trimChars)

		System.String string3 = string2.Replace("+", "-") //(String oldValue, String newValue)

		System.String string4 = string3.Replace("/", "_") //(String oldValue, String newValue)

		if (hMACSHA256 != 0)
		endif
        

		if (constant36 != 0)
            goto INSN_182721B06
        endif
		return string4
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182721B06:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	System.String GetChannelSIP(VivoxUnity.ChannelType channelType, System.String channelName)
		System.Int32 local3 = channelType.value__
		System.String issuer = this.Issuer
		System.String vivoxDomain = this.VivoxDomain

		if (local3 != 0)

		    if (local3 != 0)

		        if (local3 != 1)
                    goto INSN_18271FB1E
                endif
		    else
		        VivoxUnity.Channel3DProperties channel3DProperties = new VivoxUnity.Channel3DProperties()

		        channel3DProperties..ctor()
		        ulong local9 = 0
		        System.Int32 1 = 1
		    else

		        INSN_18271FB1E:
		        ulong local10 = 0
		    endif
            
		    ulong local11 = 0
		endif
        

		System.String channelSIP = ProjectM.VivoxConnectionSystem.GetChannelSIP(local10, issuer, channelName, vivoxDomain, local11) //(ChannelType channelType, String issuer, String channelName, String domain, Channel3DProperties channel3DProperties)
		return channelSIP



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static System.String GetChannelSIP(VivoxUnity.ChannelType channelType, System.String issuer, System.String channelName, System.String domain, VivoxUnity.Channel3DProperties channel3DProperties)
		System.Int32 local5 = channelType.value__

		if (local5 != 0)

		    if (local5 != 0)

		        if (local5 == 1)
		            System.String[] local6 = new System.String[issuer]

		            if ("sip:confctl-e-" != 0)

		                if ("sip:confctl-e-" == 0)
                            goto INSN_18271F84C
                        endif
		            endif
                    
		            local6[0] = "sip:confctl-e-"

		            if (issuer == 0)
                        goto INSN_18271F45E
                    endif

		            if ("sip:confctl-e-" == 0)
                        goto INSN_18271F86C
                    endif

		            INSN_18271F45E:
		            local6[1] = issuer

		            if ("." == 0)
                        goto INSN_18271F4A2
                    endif

		            if ("." == 0)
                        goto INSN_18271F88C
                    endif

		            INSN_18271F4A2:
		            local6[2] = "."

		            if (channelName == 0)
                        goto INSN_18271F4D8
                    endif

		            if ("." == 0)
                        goto INSN_18271F8AC
                    endif

		            INSN_18271F4D8:
		            local6[3] = channelName

		            if ("@" == 0)
                        goto INSN_18271F51C
                    endif

		            if ("@" == 0)
                        goto INSN_18271F8CC
                    endif

		            INSN_18271F51C:
		            local6[4] = "@"

		            if (domain == 0)
                        goto INSN_18271F552
                    endif

		            if ("@" == 0)
                        goto INSN_18271F8EC
                    endif

		            INSN_18271F552:
		        else

		            if (constant52 == 0)
		                VivoxUnity.Channel3DProperties channel3DProperties = new VivoxUnity.Channel3DProperties()

		                channel3DProperties..ctor()
		            endif
                    
		            System.Int64 local9 = 4
		            System.Object[] local10 = new System.Object[4]

		            if (issuer == 0)
                        goto INSN_18271F5BE
                    endif

		            if (local10 == 0)
                        goto INSN_18271F90C
                    endif

		            INSN_18271F5BE:
		            local10[0] = issuer

		            if (channelName == 0)
                        goto INSN_18271F5F4
                    endif

		            if (local10 == 0)
                        goto INSN_18271F92C
                    endif

		            INSN_18271F5F4:
		            local10[1] = channelName

		            if (constant52 == 0)
                        goto INSN_18271F62A
                    endif

		            if (local10 == 0)
                        goto INSN_18271F94C
                    endif

		            INSN_18271F62A:
		            local10[2] = constant52

		            if (domain == 0)
                        goto INSN_18271F660
                    endif

		            if (local10 == 0)
                        goto INSN_18271F96C
                    endif

		            INSN_18271F660:
		            local10[3] = domain

		            System.String string = System.String.Format("sip:confctl-d-{0}.{1}{2}@{3}", local10) //(String format, Object[] args)
		        else
		            System.Int64 local13 = 6
		            System.String[] local14 = new System.String[6]

		            if ("sip:confctl-g-" != 0)

		                if ("sip:confctl-g-" == 0)
                            goto INSN_18271F98C
                        endif
		            endif
                    
		            local14[0] = "sip:confctl-g-"

		            if (issuer == 0)
                        goto INSN_18271F70E
                    endif

		            if ("sip:confctl-g-" == 0)
                        goto INSN_18271F9AC
                    endif

		            INSN_18271F70E:
		            local14[1] = issuer

		            if ("." == 0)
                        goto INSN_18271F752
                    endif

		            if ("." == 0)
                        goto INSN_18271F9CC
                    endif

		            INSN_18271F752:
		            local14[2] = "."

		            if (channelName == 0)
                        goto INSN_18271F788
                    endif

		            if ("." == 0)
                        goto INSN_18271F9EC
                    endif

		            INSN_18271F788:
		            local14[3] = channelName

		            if ("@" == 0)
                        goto INSN_18271F7CC
                    endif

		            if ("@" == 0)
                        goto INSN_18271FA0C
                    endif

		            INSN_18271F7CC:
		            local14[4] = "@"

		            if (domain == 0)
                        goto INSN_18271F802
                    endif

		            if ("@" == 0)
                        goto INSN_18271FA2C
                    endif

		            INSN_18271F802:
		        endif
                
		        local14[5] = domain

		        System.String string2 = System.String.Concat(local14) //(String[] values)
		    endif
            
		endif
        
		return ""
		throw new System.NullReferenceException()

		INSN_18271F84C:

		INSN_18271F86C:

		INSN_18271F88C:

		INSN_18271F8AC:

		INSN_18271F8CC:

		INSN_18271F8EC:

		INSN_18271F90C:

		INSN_18271F92C:

		INSN_18271F94C:

		INSN_18271F96C:

		INSN_18271F98C:

		INSN_18271F9AC:

		INSN_18271F9CC:

		INSN_18271F9EC:

		INSN_18271FA0C:

		INSN_18271FA2C:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	System.Void .ctor()
		this.vxi = 1337
		this.Issuer = ""
		this.Secret = ""
		this.AppUserId = ""
		this.AppUserPwd = ""
		this.VivoxDomain = ""
		this.APIEndpoint = ""

		System.Guid guid = System.Guid.NewGuid()
		this.IsLoggingEnabled = True
		this.ChannelGuid = constant23

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static System.Void .cctor()
		ulong local0 = 0

		..ctor()
		ProjectM.VivoxConnectionSystem.UnixEpoch = local0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	System.Void <OnUpdate>b__18_2(Unity.Entities.Entity entity, ProjectM.Network.VivoxClientStateEvent& clientEvent, ProjectM.Network.FromCharacter& fromCharacter)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.HasComponent<ProjectM.Network.User>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.Entity character = fromCharacter.Character

		    System.Boolean boolean2 = this.HasComponent<ProjectM.CharacterVoiceActivity>(character) //(Entity entity)

		    if (boolean2 != False)
		        ulong local11 = 0

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.Network.User componentData = this.GetComponentData<ProjectM.Network.User>(local11) //(Entity entity)
		        ulong local14 = 0

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        ProjectM.CharacterVoiceActivity componentData2 = this.GetComponentData<ProjectM.CharacterVoiceActivity>(local14) //(Entity entity)

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        this.SetComponentData<ProjectM.CharacterVoiceActivity>()
		    endif
            

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager
		    ulong local25 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(entityManager6, entity, local25) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	System.Void <OnUpdate>b__18_0(Unity.Entities.Entity entity, ProjectM.Network.VivoxClientStateEvent& clientEvent)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local6 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager, entity, local6) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	System.Void <HandleClientLoginMessages>b__20_0(Unity.Entities.Entity entity, ProjectM.Network.VivoxClientEvent& clientEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local6 = 0
		System.Int64 local9 = 4

		if (constant17 == 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.Network.User>()

		    if (boolean == False)
                goto INSN_182722982
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Network.User componentData = this.GetComponentData<ProjectM.Network.User>()
		    ulong local16 = 0
		      = componentData.
		    System.Byte byte0002 = componentData.CharacterName.bytes.offset0032.byte0002
		    System.Byte byte0050 = componentData.CharacterName.bytes.byte0050
		      = componentData.

		    System.String string = .ToString()
		    System.String[] local24 = new System.String[local16]

		    if ("sip:." != 0)

		        if (local24 == 0)
                    goto INSN_1827229C6
                endif
		    endif
            
		    local24[0] = "sip:."
		    System.String issuer = this.Issuer

		    if (issuer == 0)
                goto INSN_182721E85
            endif

		    if (local24 == 0)
                goto INSN_1827229E6
            endif

		    INSN_182721E85:
		    local24[1] = issuer

		    if ("." == 0)
                goto INSN_182721EC9
            endif

		    if ("." == 0)
                goto INSN_182722A06
            endif

		    INSN_182721EC9:
		    local24[2] = "."

		    if (string == 0)
                goto INSN_182721EFF
            endif

		    if ("." == 0)
                goto INSN_182722A26
            endif

		    INSN_182721EFF:
		    local24[3] = string

		    if (".@" == 0)
                goto INSN_182721F43
            endif

		    if (".@" == 0)
                goto INSN_182722A46
            endif

		    INSN_182721F43:
		    local24[4] = ".@"
		    System.String vivoxDomain = this.VivoxDomain

		    if (vivoxDomain == 0)
                goto INSN_182721F7D
            endif

		    if (".@" == 0)
                goto INSN_182722A66
            endif

		    INSN_182721F7D:
		    local24[5] = vivoxDomain

		    System.String string2 = System.String.Concat(local24) //(String[] values)
		    System.String issuer2 = this.Issuer

		    System.TimeSpan timeSpan = System.TimeSpan.FromSeconds(byte0050) //(Double value)
		    ulong local33 = 0

		    ..ctor(timeSpan) //(T value)

		    System.Int32 int32 = ProjectM.VivoxConnectionSystem.SecondsSinceUnixEpochPlusDuration()
		    System.Int32 int322 = this.vxi
		    int322 += 1
		    this.vxi = int322
		    ProjectM.VivoxConnectionSystem/Claims claims = new ProjectM.VivoxConnectionSystem/Claims()

		    claims..ctor()
		    claims.iss = issuer2
		    claims.exp = int32
		    claims.vxa = int32
		    claims.vxi = int322
		    claims.f = int32
		    System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		    list..ctor()

		    System.String string3 = ProjectM.VivoxConnectionSystem.Base64URLEncode("{}") //(String plainText)

		    list.Add(string3) //(T item)

		    System.String string4 = UnityEngine.JsonUtility.ToJson(claims) //(Object obj)

		    System.String string5 = ProjectM.VivoxConnectionSystem.Base64URLEncode(string4) //(String plainText)

		    list.Add(string5) //(T item)

		    System.String string6 = System.String.Join(".", list) //(String separator, IEnumerable`1 values)

		    System.String string7 = ProjectM.VivoxConnectionSystem.SHA256Hash(".", string6) //(String secret, String message)

		    list.Add(string7) //(T item)

		    System.String string8 = System.String.Join(".", list) //(String separator, IEnumerable`1 values)

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		      = fixedString512.
		    this.VoiceProperties = constant105
		    this.VoiceProperties = byte0002
		    this.VoiceProperties = constant105
		    this.VoiceProperties = byte0002
		    this.VoiceProperties = constant105
		    this.VoiceProperties = byte0002
		    this.VoiceProperties = constant105
		    this.VoiceProperties = byte0002

		    if (list != 0)
                goto INSN_182722220
            endif

		    Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		      = fixedString128.

		    Unity.Collections.FixedString128 fixedString1282 = Unity.Collections.FixedString128.op_Implicit()
		      = fixedString1282.

		    Unity.Collections.FixedString128 fixedString1283 = Unity.Collections.FixedString128.op_Implicit()
		      = fixedString1283.

		    Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString64.
		    System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014
		    System.Byte byte00142 = fixedString64.bytes.offset0032.byte0014
		    fixedString64. = byte0014
		    fixedString64. = byte00142
		    fixedString64. = byte0014
		    fixedString64. = byte00142
		    fixedString64. = byte0014
		    fixedString64. = byte00142
		    fixedString64. = byte0014
		    fixedString64. = byte00142

		    if (list != 0)
                goto INSN_182722401
            endif
		    fixedString64.utf8LengthInBytes = byte0014
		    fixedString64. = byte00142
		    fixedString64.bytes.offset0016.byte0014 = byte0014
		    fixedString64.bytes.offset0032.byte0014 = byte00142

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.VivoxServerLoginEvent>()
		endif
        

		if (constant17 != 1)
            goto INSN_18272297D
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.Network.User>()

		if (boolean2 == False)
            goto INSN_182722982
        endif

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		ProjectM.Network.User componentData2 = this.GetComponentData<ProjectM.Network.User>()
		  = componentData2.
		System.Byte byte00022 = componentData2.CharacterName.bytes.offset0032.byte0002
		System.Byte byte00502 = componentData2.CharacterName.bytes.byte0050
		  = componentData2.

		System.String string9 = .ToString()
		System.Int64 local103 = 6
		System.String[] local104 = new System.String[6]

		if ("sip:." == 0)
            goto INSN_1827225AF
        endif

		if (local104 == 0)
            goto INSN_182722A86
        endif

		INSN_1827225AF:
		local104[0] = "sip:."
		System.String issuer3 = this.Issuer

		if (issuer3 == 0)
            goto INSN_1827225E9
        endif

		if (local104 == 0)
            goto INSN_182722AAC
        endif

		INSN_1827225E9:
		local104[1] = issuer3

		if ("." == 0)
            goto INSN_18272262D
        endif

		if ("." == 0)
            goto INSN_182722ACC
        endif

		INSN_18272262D:
		local104[2] = "."

		if (string9 == 0)
            goto INSN_182722663
        endif

		if ("." == 0)
            goto INSN_182722AEC
        endif

		INSN_182722663:
		local104[3] = string9

		if (".@" == 0)
            goto INSN_1827226A7
        endif

		if (".@" == 0)
            goto INSN_182722B0C
        endif

		INSN_1827226A7:
		local104[4] = ".@"
		System.String vivoxDomain2 = this.VivoxDomain

		if (vivoxDomain2 == 0)
            goto INSN_1827226E1
        endif

		if (".@" == 0)
            goto INSN_182722B2C
        endif

		INSN_1827226E1:
		local104[5] = vivoxDomain2

		System.String string10 = System.String.Concat(local104) //(String[] values)

		System.String string11 = .ToString()
		VivoxUnity.Channel3DProperties voiceProperties = this.VoiceProperties
		System.Int64 local115 = 1

		System.String channelSIP = ProjectM.VivoxConnectionSystem.GetChannelSIP()
		System.String secret = this.Secret

		System.TimeSpan timeSpan2 = System.TimeSpan.FromSeconds(byte00502) //(Double value)
		ulong local121 = 0

		..ctor(timeSpan2) //(T value)

		System.Int32 int323 = ProjectM.VivoxConnectionSystem.SecondsSinceUnixEpochPlusDuration(local121) //(Nullable`1 duration)
		System.Int32 int324 = this.vxi
		int324 += 1
		this.vxi = int324
		int324 = int323

		System.String string12 = ProjectM.VivoxConnectionSystem.vxGenerateJoinToken()

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Collections.FixedString512 fixedString5122 = Unity.Collections.FixedString512.op_Implicit()
		  = fixedString5122.
		this.VoiceProperties = constant174
		this.VoiceProperties = byte00022
		this.VoiceProperties = constant174
		this.VoiceProperties = byte00022
		this.VoiceProperties = constant174
		this.VoiceProperties = byte00022
		this.VoiceProperties = constant174
		this.VoiceProperties = byte00022

		Unity.Collections.FixedString128 fixedString1284 = Unity.Collections.FixedString128.op_Implicit()
		  = fixedString1284.
		System.Byte byte00143 = fixedString1284.bytes.offset0080.byte0014
		System.Byte byte00144 = fixedString1284.bytes.offset0096.byte0014
		fixedString1284. = byte00143
		fixedString1284. = byte00144
		fixedString1284. = byte00143
		fixedString1284. = byte00144
		fixedString1284. = byte00143
		fixedString1284. = byte00144
		fixedString1284. = byte00143
		fixedString1284. = byte00144

		Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.Network.VivoxServerChannelEvent>()

		INSN_18272297D:

		INSN_182722982:

		Unity.Entities.EntityManager entityManager7 = base.EntityManager
		ulong local144 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager7, entity, local144) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		return
		throw new System.NullReferenceException()

		INSN_1827229C6:

		INSN_1827229E6:

		INSN_182722A06:

		INSN_182722A26:

		INSN_182722A46:

		INSN_182722A66:

		INSN_182722A86:

		INSN_182722AAC:

		INSN_182722ACC:

		INSN_182722AEC:

		INSN_182722B0C:

		INSN_182722B2C:



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	System.Void <RejectClientLoginMessages>b__21_0(Unity.Entities.Entity entity, ProjectM.Network.VivoxClientEvent& clientEvent, ProjectM.Network.FromCharacter& fromCharacter)

		if (constant8 == 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.Network.User>()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    if (boolean == False)
                goto INSN_182722E7D
            endif

		    ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		    ProjectM.NetworkedEntity localCharacter = componentData.LocalCharacter
		    System.UInt64 platformId = componentData.PlatformId
		      = componentData.
		    System.Byte byte0002 = componentData.CharacterName.bytes.offset0016.byte0002
		    System.Byte byte00022 = componentData.CharacterName.bytes.offset0032.byte0002
		    System.Byte byte0050 = componentData.CharacterName.bytes.byte0050
		      = componentData.

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.VivoxServerRejectEvent>()
		endif
        

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		INSN_182722E7D:
		ulong local25 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager4, entity, local25) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CharacterVoiceActivity>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant36
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant46 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant46' (constant value of type System.UInt16)}, local16, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 2
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxClientStateEvent>()
		local25[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local25[1] = componentType3
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		ulong local29 = 0
		ulong local30 = 0
		System.Int32 constant66 = 1
		this.<>OnUpdate_LambdaJob1_entityQuery = constant65

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant66' (constant value of type System.UInt16)}, local29, local30) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local32 = 1
		Unity.Entities.EntityQueryDesc[] local33 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local33[0] = entityQueryDesc3
		System.Int64 local36 = 1
		Unity.Entities.ComponentType[] local37 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxClientStateEvent>()
		local37[0] = componentType4
		entityQueryDesc3.All = local37

		[instruction error - managed method being called is null]
		ulong local40 = 0
		ulong local41 = 0
		System.Int32 constant84 = 1
		this.<>OnUpdate_LambdaJob2_entityQuery = constant83

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant84' (constant value of type System.UInt16)}, local40, local41) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3

		if (constant86 == local17)
		endif
        
		System.Int64 local43 = 1
		Unity.Entities.EntityQueryDesc[] local44 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local44[0] = entityQueryDesc4
		System.Int64 local47 = 2
		Unity.Entities.ComponentType[] local48 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxClientEvent>()
		local48[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local48[1] = componentType6
		entityQueryDesc4.All = local48

		[instruction error - managed method being called is null]
		ulong local52 = 0
		ulong local53 = 0
		System.Int32 constant105 = 1
		this.<>HandleClientLoginMessages_LambdaJob0_entityQuery = constant104

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleClientLoginMessages_LambdaJob0", {'constant105' (constant value of type System.UInt16)}, local52, local53) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleClientLoginMessages_LambdaJob0_profilerMarker = intPtr4
		System.Int64 local55 = 1
		Unity.Entities.EntityQueryDesc[] local56 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local56[0] = entityQueryDesc5
		System.Int64 local59 = 2
		Unity.Entities.ComponentType[] local60 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxClientEvent>()
		local60[0] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local60[1] = componentType8
		entityQueryDesc5.All = local60

		[instruction error - managed method being called is null]
		ulong local64 = 0
		ulong local65 = 0
		System.Int32 constant126 = 1
		this.<>RejectClientLoginMessages_LambdaJob0_entityQuery = constant125

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RejectClientLoginMessages_LambdaJob0", {'constant126' (constant value of type System.UInt16)}, local64, local65) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RejectClientLoginMessages_LambdaJob0_profilerMarker = intPtr5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CharacterVoiceActivity>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxClientStateEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxClientStateEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleClientLoginMessages_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxClientEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRejectClientLoginMessages_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.VivoxClientEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001AE5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


