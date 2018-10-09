基础模块包含**Core，Graphics，Mathematics，Net，Unity**，5大内容，是引擎的基础主题

大部分和跨平台相关的内容都集中在这四个部分中，特别是Unity（后期名称会改成Untity）中。

Core，Graphics，Mathematics从WildMagic5发展而来，想要学习了解WildMagic可以看一本基于WildMagic4的书《3D Game Engine Design》。

**Core**包含了核心的对象序列化结构，目录结构，内存管理，智能指针，时间管理，XMLJson等。

	class Object
	{

	public:
		virtual void Enable(bool enable);
		bool IsEnable() const;

		virtual void SetActivate(bool act);
		bool IsActivated() const;

		// 运行识别信息
	public:
		virtual const Rtti& GetRttiType () const;
		virtual unsigned short GetRttiVersion () const;
		bool IsExactly (const Rtti& type) const;
		bool IsDerived (const Rtti& type) const;
		bool IsExactlyTypeOf (const Object* object) const;
		bool IsDerivedTypeOf (const Object* object) const;
		static const Rtti TYPE;

		// 用户数据
	public:
		void SetUserDataFloat (const std::string &name, float val);
		float GetUserDataFloat (const std::string &name, bool *isValied=0) const;

		void SetUserDataString(const std::string &name, const std::string &val);
		std::string GetUserDataString(const std::string &name, bool *isValied = 0) const;

		void SetUserData (const std::string &name, const Any &any);
		Any GetUserDataAny (const std::string &name, bool *isValied=0) const;
		template <typename T>
		T GetUserData (const std::string &name, bool *isValued=0) const;

		void SetUserDataPointer(const std::string &name, void *p);
		void *GetUserDataPointer(const std::string &name, bool *isValied=0) const;

		// 资源路径
	public:
		void SetResourcePath (const std::string& name);
		const std::string& GetResourcePath () const;
		const FString& GetResourcePathFString() const;

		Stream *mCurStream; //当前用于序列化的

		// 名称
	public:
		virtual void SetName(const std::string& name);
		const std::string& GetName() const;
		const FString &GetNameFString() const;
		virtual Object* GetObjectByName(const std::string& name);
		virtual void GetAllObjectsByName(const std::string& name,
			std::vector<Object*>& objects);

		template <typename T>
		T *GetObjectByNameCast (const std::string &name);

		// ID
	public:
		virtual void SetID(int id);
		int GetID() const;
		virtual Object* GetObjectByID(int id);
		virtual void GetAllObjectsByID(int id,
			std::vector<Object*>& objects);

	private:
		int mID;

		// 事件
	public:
		void ComeInEventWorld();
		void GoOutEventWorld();
		bool IsInEventWorld() const;

		ObjectEventHandler *GetEventHandler();

		virtual void OnEvent(Event *event);

		// Visitor
	public:
		PX2_VISITOR;

		// Script
	public:
		void SetUserScriptName(const std::string &scriptName);
		const std::string &GetUserScriptName() const;
		const std::string &GetScriptName() const;

		virtual bool RegistToScriptSystem();
		virtual bool UnRegistToScriptSystem();
		bool IsRegistedToScriptSystem();

		// 属性
		// 编辑器中使用
	public:
		enum PropertyType
		{
			PT_INT,
			PT_INTSLIDER,
			PT_FLOAT,
			PT_FLOATSLIDER,
			PT_BOOL,
			PT_BOOLCHECK,
			PT_COLOR3FLOAT3,
			PT_FLOAT2,
			PT_FLOAT3,
			PT_FLOAT4,
			PT_APOINT3,
			PT_APOINT4,
			PT_AVECTOR3,
			PT_AVECTOR4,
			PT_SIZE,
			PT_RECT,
			PT_STRING,
			PT_STRINGBUTTON,
			PT_ENUM,
			PT_TRANSFORM,
			PT_EMFLOAT,
			PT_EMFLOATRANGE,
			PT_EMFLOAT3,
			PT_EMFLOAT3RANGE,
			PT_EMFLOAT3COLOR,
			PT_EMFLOAT3COLORRANGE,
			PT_CLASS,
			PT_MAX_TYPE
		};

		struct PX2_ENGINE_ITEM PropertyObject
		{
			PropertyObject ();
			~PropertyObject ();

			std::string Tag;
			std::string Name;
			PropertyType Type;
			bool Enable;
			Any Data;
			Any Data1; // 如果是枚举,将枚举选项放在这里
			float SliderMin;
			float SliderMax;

			PropertyObject *GetPropertyByTag (const std::string &tag);
			PropertyObject *GetPropertyByName (const std::string &name);

			std::vector<PropertyObject> SubObjects;
		};

		virtual void RegistProperties ();
		virtual void OnPropertyChanged (const PropertyObject &obj);
		void SetNamePropChangeable (bool isNamePropChangeable);
		bool IsNamePropChangeable () const;

		std::string AddProperty (const std::string &name, PropertyType type,
			const Any &data, bool enable=true);
		std::string AddPropertyClass (const std::string &name);
		std::string AddProperty (PropertyObject &obj);
		std::string AddPropertyFloatSlider(const std::string &name, float val,
			float min, float max, bool enable=true);
		std::string AddPropertyEnum (const std::string &name, int val,
			const std::vector<std::string> &enums, bool enable=true);
		void RemoveAllProperties ();

		std::string AddPropertySub (const std::string &parTag, const std::string &name,
			PropertyType type, const Any &data, bool enable=true);
		std::string AddPropertyEnumSub (const std::string &parTag, const std::string &name,
			int val, const std::vector<std::string> &enums, bool enable=true);

		const std::vector<PropertyObject> &GetProperties () const;
		std::vector<PropertyObject> &GetProperties ();

		PropertyObject *GetPropertyByName (const std::string &name);
		PropertyObject *GetPropertyByTag (const std::string &tag);

		// 持久化
	public:
		typedef Object* (*FactoryFunction)(InStream& stream);
		typedef std::map<std::string, FactoryFunction> FactoryMap;
		static bool RegisterFactory ();
		static void InitializeFactory ();
		static void TerminateFactory ();
		static FactoryFunction Find (const std::string& name);
		static Object* Factory (InStream& source);
		virtual void Load (InStream& source);
		virtual void Link (InStream& source);
		virtual void PostLink ();
		virtual bool Register (OutStream& target) const;
		virtual void Save (OutStream& target) const;
		virtual int GetStreamingSize (Stream &stream) const;
		Object* Copy (const std::string& uniqueNameAppend);

		unsigned short GetReadedVersion () const;
	};


**Mathematics**包含一个数学库

**Net**从PocoLib发展而来，并且加入的一个跨平台的游戏服务器引擎，在Windows平台上使用IOCP完成端口，在Linux平台使用Epoll模型。同时还支持一个Http服务器和一个WebSocket服务器。

**Unity**则是一个包含众多功能的一个工具集Lib，包含Accout，Arduino，Bluetooth，CSV，Curl，ResourceManager，DataBase，SoundSystem，Voice等。其中语音识别是一个跨平台识别方案，包含了跨平台的录音和播放。