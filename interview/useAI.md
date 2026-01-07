你是一个专业的前端设计师, 我会给你一段react+tailwindcss+dailyUI的代码, 
关于网络请求的部分, 尽量使用react query,你按照要求进行最小的更改并满足要求, 
能不加hook的地方就不加hook,同时对于页面布局的修改, 能不改内在的逻辑就不改内在的逻辑,
同时保留原有的注释, 并告诉我修改的地方。

上述为调用ai帮我们完成代码时的最好提示。在目前的环境中,会使用ai的人进行软件开发会更加快速同时错误率也会大大降低,使用ai debug代码 时也会更加迅速。

# 对于ai的使用,一些我的心得:
1. 首先, ai是一个很好的工具,但是它并不是万能的,它只能为你提供一些参考,而不能完全替代你手动的代码编写,就好比我在项目中遇到的一个问题。

 // 发送post数据部分
  const { mutate } = useMutation({
    mutationKey: ["creatOrUpdateRole"],
    mutationFn: async (data: any) => {
      if (initialData === null) {
        const res = await tuanchat.roleController.createRole({});
        console.warn(`创建角色信息`);
        if (res.success) {
          const roleId = res.data;
          if (roleId) {
            const updateRes = await tuanchat.roleController.updateRole({
              roleId,
              roleName: data.name,
              description: data.description,
            },
            );
            console.warn(`成功${roleId}`);
            return updateRes;
          }
          else {
            console.error(`更新角色信息失败`);
            return undefined;
          }
        }
        else {
          console.error("创建角色失败");
        }
      }
      else {
        const updateRes = await tuanchat.roleController.updateRole({
          roleId: initialData?.id as number,
          roleName: data.name,
          description: data.description,
        },
        );
        return updateRes;
      }
    }});
这是一段使用react Query的代码，用于创建或更新一个角色。首先，它通过调用`tuanchat.roleController.createRole`方法创建一个角色，如果创建成功，则返回创建的角色信息。如果创建失败，则返回undefined。如果角色已经存在，则调用`tuanchat.roleController.updateRole`方法更新角色信息，并返回更新后的角色信息。

该方法并没有什么错误,但是它的实现方式是有问题的。因为实际上如果initialData不存在,传入的实际上是一个undefined,而不是一个null,这一端虽然是JavaScript的问题,但依旧反馈了一个问题,那就是AI根本看不出来这里的错误,后面还是我自己调试出来的,把null改为undefined,问题解决。


2. 不要过于依赖ai,它只是一个工具,它不能替代你手动的代码编写,而且它也不是万能的,它只是一个帮助人,而不是一个万能的人。
因为ai本身也不准确,如对于一个useEffect的优化,它可能要么返回错误的代码,要么返回根本没有达成效果的代码,而当你使用自己的方式优化时,ai才能够依据你的代码,返回正确的代码。
所以,不要过于依赖ai,一些细节的框架还是要手写。


3. 上述为使用ai的弊端,接下来为如何引导ai正确输出令人满意的代码。

(1) 要具有提示词
如 你是一个专业的前端设计师 ,这就是一段提示词,用于表示ai的角色,同时,它也会根据提示词,来确定ai的输出

(2) 要具有详细描述
如 daisyUI + tailwindcss + react ,这样就可以让ai根据详细描述来输出对应的代码。

(3) 当你明确不想要一些东西时,如useEffect,那么你可以在提示词中添加不要useEffect
注意: 此方法要反复强调,否则ai在写代码时还是会输出useEffect。


## 使用AI的提示语:
1. 避免使用一些不喜欢的格式(如直接将代码生成到文件中)
现在，我会问你一些关于前端方面的问题，关于这些问题，你只能直接在对话中输出对应的代码和建议，而不是输出到文件中，请你将它作为你目前的原则