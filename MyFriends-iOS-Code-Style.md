
## Любой проект начинаем с добавления в репозиторий .gitignore
https://github.com/github/gitignore/blob/master/Objective-C.gitignore


## Общие рекомендации по именованию свойств/методов/тп от Apple
https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html


## Работа с графическими ресурсами
* Используем .assets  
* Предпочтение отдаем pdf  
* Придерживаемся правил именования, описанных по ссылке: https://github.com/dkhamsing/ios-asset-names

## Форматирование кода
Конкретные рекомендации по форматированию пока опустил, скорее всего для этих целей будем использовать [Uncrustify](https://github.com/benoitsan/BBUncrustifyPlugin-Xcode), дабы не терять на этом мотивацию и не превращаться в роботов ;-)


# Code Style
За основу были взяты  
https://github.com/badoo/objective-c-style-guide  
https://github.com/github/objective-c-style-guide


## Nullability
С Xcode 6.3 Apple внедрила [nullability annotation](https://developer.apple.com/swift/blog/?id=25) в Objective-C компилятор. Что позволяет на выходе получить более выразительное API и возможность "видеть" Objective-C код из Swift.

``` objective-c
// MyClass.h

NS_ASSUME_NONNULL_BEGIN

@interface MyClass : NSObject
@property (nonatomic, copy) NSString *myString; //Assumed non-nil
@property (nonatomic, assign) BOOL myBoolean;
@property (nonatomic, copy, readonly, nullable) NSString *myOtherString;

// Weak properties must be nullable. Compiler will not complain if never set to nil by
// the programmer. If not annotated as nullable, property still set to nil by runtime
@property (nonatomic, weak, nullable) id delegate; though.

- (instancetype)initWithString:(NSString *)string otherString:(nullable NSString *)otherString;

@end

NS_ASSUME_NONNULL_END

// MyClass.m

NS_ASSUME_NONNULL_BEGIN

// Don't forget to annotate class extensions and categories
@interface MyClass()
//
@end

NS_ASSUME_NONNULL_END

@implementation MyClass
//
@end
```
**Важно:** аннотации показывают намерения, но не изменяют сгенерированный код, поэтому проверка на nil все равно нужна (в качестве примера, это передача через параметр блока с аннотацией nonull, в коде перед вызовом блока необходима проверка)


## Dot-Notation Syntax
Dot-Notation должен быть использован **всегда** для доступа и изменения свойств (в том числе внутри файла реализации, за исключением init/dealloc методов, в них обращаемся к ivar'у, во избежании сайд эффекта переопределенного сеттер/геттера). В остальных случаях используем Bracket-Notation.

**For example:**
``` objective-c
view.backgroundColor = [UIColor orangeColor];
[UIApplication sharedApplication].delegate;
```

**Not:**
``` objective-c
[view setBackgroundColor:[UIColor orangeColor]];
UIApplication.sharedApplication.delegate;
```

Dot-Notation не используем для доступа к методам, Objective-C дает такую возможность, но это всего лишь синтаксический сахар.

**Example. Not allowed:**
``` objective-c
UIApplication *application = UIApplication.sharedApplication
```

Bracket-Notation также используем для getter методов
``` objective-c
@property (getter=isFinished) BOOL finished;
if ([operation isFinished]) // Correct
if (operation.finished) // Correct
if (operation.isFinished) // Wrong
```


## Declaration
* Не используем ivar'ы, если только есть необходимость изменить тип отличный от объявленного свойства. Например, свой-во объявлено, как `NSArray`, а в реализации необходимо использовать `NSMutableArray`
* При объявлении свойств явно указывать все необходимые аттрибуты `nonatomic|atomic, strong|weak|copy|assign|unsafe_unretained`. При необходимости `nullable|nonull`, `readonly|readwrite`, `getter|setter`
* Объявлять сво-во readonly, если устанавливается только однажды в init
* Не использовать `@synthesize` явно, если компилятор того не требует
* Если в сабклассе необходимо переопределить тип свойства (при условии, что новый тип является наследником старого, в случае с протоколами, новый тип должен наследовать все протоколы от старого), объявляем свойство с аналогичным именем и новым типом, в файле реализации используем директиву @dynamic для данного свойства.
* ivar'ы должны начинаться с подчеркивания


## Code width
Предлагаю не ограничивать ширину кода. Но естественно в пределах разумного. Стараемся форматировать код красиво, там где необходимо с переносами, дополнительными табами и тп. Используем свои решения ;)


## Code Organisation
Для разбиения кода внутри класса используем `#pragma mark`. Так же стараемся придерживаться порядка #pragma mark'ов. Ниже в примере pragma mark'и указаны в предпочтительном порядке

``` objective-c
#pragma mark - Init

- (instancetype)init {}
- (void)dealloc {}



#pragma mark - NSCopying

- (id)copyWithZone:(NSZone *)zone {}




#pragma mark - NSObject

- (NSString *)description {}




#pragma mark - Lifecycle View Controller

- (void)viewDidLoad {}
- (void)viewWillAppear:(BOOL)animated {}
- (void)didReceiveMemoryWarning {}




#pragma mark - Layout

- (void)layoutSubview {}
- (void)viewDidLayoutSubview {}




#pragma mark - IBActions

- (IBAction)submitData:(id)sender {}




#pragma mark - Setters & Getters

- (void)setCustomProperty:(id)value {}
- (id)customProperty {}




#pragma mark - Public

- (void)publicMethod {}




#pragma mark - Private

- (void)privateMethod {}




#pragma mark - Helpers
#pragma mark - Custom Pragma Marks
#pragma mark - Protocol conformance
#pragma mark - UITextFieldDelegate
#pragma mark - UITableViewDataSource
#pragma mark - UITableViewDelegate
```

**Желательно:** после pragma mark'а одна пустая строка до метода, между логическими блоками pragma mark 4 пустые строки

Порядок pragma mark'ов согласно приоритетов:
``` objective-c
#pragma mark - Init
#pragma mark - NSCopying
#pragma mark - NSObject
#pragma mark - Lifecycle View Controller
#pragma mark - Layout
#pragma mark - IBActions
#pragma mark - Setters & Getters
#pragma mark - Public
#pragma mark - Private
#pragma mark - Helpers
#pragma mark - Custom Pragma Marks
#pragma mark - Protocol conformance
```


## Naming
* При именовании класса придерживаемся следующего правила <project_prefix><class_name> (`MFClass`)
* При именовании категории - Class+<project_prefix><category_name> (`NSObject+MFMethods`)
* При именовании файлов класса придерживаемся следующих правил:
    * **protected**, выносим свойства/инстансы/методы через неименованную категорию для доступа в наследниках. Имя файла: `MFClass.protected.h`
    * **internal**, выносим свойства/инстансы/методы через неименованную категорию для доступа в рамках единого логического модуля. Имя файла: `MFClass.internal.h`
    * **private**, выносим свойства/инстансы/методы через неименованную категорию для доступа, например, из категории с приватными методами. Имя файла: `MFClass.private.h`
* При именовании методов внутри класса придерживаемся следующих правил:
    * **public** методы, без всякиз префиксов, просто название метода `- (void)publicMethod;`
    * **protected/private** методы, к наванию добавляем нижнее подчеркивание + префикс проекта `- (void)_mf_privateMethod`
* При именовании методов категории придерживаемся следующих правил:
    * **public** методы, в случае, если категория расширение стороннего класса, добавляем префикс проекта `- (void)mf_publicCategoryMethod`. Если же это расширение нашего класса, к которому мы имеем полноценный доступ и категорию используем для разбиения общей кодовой базы класса на более мелкие логически-свзанные модули6 то префикс не требуется.
    * **private** методы именуем согласно общему правилу

## Enumeration
* Для объявления перечисления используем NS_ENUM/NS_OPTIONS
* Имена для перечислений задаем autocomplete-friendly, пусть и читаются не совсем по английски

**Example:**
``` objective-c
typedef NS_ENUM(MFCollectionViewLayoutMode, NSUInteger) {
     MFCollectionViewLayoutModeGrid,
     MFCollectionViewLayoutModeFullscreen
}
```

**Not:**
``` objective-c
typedef NS_ENUM(BMACollectionViewLayoutMode, NSUInteger) {
     MFCollectionViewLayoutGridMode,
     MFCollectionViewLayoutFullscreenMode
}
```

## Constants
* При объявлении констант придерживаемся следующих правил:
    * используем `static const` вместо `#define`
    * если область видимости константы в пределах файла, имя начинается с префикса **k** (`kMaxWidhtCell`)
    * если область видимости проект (объявляем константу в заголовочном файле), во-первых используем extern, во-вторых придерживаемся именования <class_name><constant_name> (`MFClassNameConstantName`)


## Comments
Оставленный комментарий должен содержать ответ на вопрос **почему** данный кусок кода что-то делает.
А в идеале комментариев совсем быть не должно ;) Код должен быть самодокументируемым. Нет смысла писать имя  автора комментария, даты и тп. Неиспользуемый код нет необходимости оставлять с коомментарием "пока не используется", просто удаляем. В случае необходимости вернуть, git в помощь.
Если блок кода получается достаточно сложным для понимания, в первую очередь надо постараться разбить его на вызов более мелких методов с понятными именами, и уж если не помогло оставить поясняющий комментарий.   
**Важно:** Если необходимо оставить комментарий вида _что-то сделать позже_, _отрефакторить_, _испарвить_, используем ключевые слова `TODO|FIXME|REFACTOR` (настроим скрипт, который будет подобного рода комментарии помечать, как warning'и и отдельно их группировать)

## Header Documentation
Документацию класса пишем в заголовочном файле в стиле пригодном для Doxygen/AppleDoc. Пишем для методов и свойств.  

**Example:**
``` objective-c
/**
 *  Designated initializer.
 *
 *  @param  repository  The repository for CRUD operations.
 *  @param  searchService The search service used to query the repository.
 *
 *  @return A BMAScheduledOperationsProcessor object.
 */
- (instancetype)initWithScheduledOperationsRepository:(id<BMAGenericUGCRepositoryProtocol>)repository
                     scheduledOperationsSearchService:(id<BMAGenericSearchServiceProtocol>)searchService;
```

**Примечание:** пока что пишем документацию выборочно и по желанию (посмотрим на профит)


## Blocks
Во избежании retain cycle предлагаю всегда использовать конструкцию [@weakify/@strongify](http://aceontech.com/objc/ios/2014/01/10/weakify-a-more-elegant-solution-to-weakself.html). Исключения составляют случаи, когда целенаправленно не хотим захватывать self в блоке (используем weakSelf внутри блока)  

**Example:**
``` objective-c
// Always use weak reference to self, even if it will not cause a retain cycle
@weakify(self);
[UIView animateWithDuration:(animated ? 0.2 : 0.0) animations:^{
    @strongify(self);
    self.inputView.hidden = hidden;
    self.inputView.userInteractionEnabled = !hidden;
    [self updateTableViewContentInsets];
    [self updateScrollIndicatorInsets];
}];
```

**Never:**
``` objective-c
[UIView animateWithDuration:(animated ? 0.2 : 0.0) animations:^{
    self.inputView.hidden = hidden;
    self.inputView.userInteractionEnabled = !hidden;
    [self updateTableViewContentInsets];
    [self updateScrollIndicatorInsets];
}];
```

## Singletons
Вообщем избегаем их использоваем, отдаем предпочтение Dependency Injection. При создании синглтона необходимо использовать thread-safe паттерн:
  
**Example:**
``` objective-c
+ (instancetype)sharedInstance {
   static id sharedInstance = nil;

   static dispatch_once_t onceToken;
   dispatch_once(&onceToken, ^{
      sharedInstance = [[self alloc] init];
   });

   return sharedInstance;
}
```

## XCode Project
* Настроить использование пробелов по 4 для tab и indent
* Задать Class Prefix и Organization принятые на проекте
* Настроить человекопонятное имя автора (настраиваться в системе, а не в XCode)
* В Build Settings включить [additional warnings](http://boredzo.org/blog/archives/2009-11-07/warnings). Если понадобится игнорировать какие-либо используем [Clang's pragma feature](http://clang.llvm.org/docs/UsersManual.html#controlling-diagnostics-via-pragmas) Возможно будет полезным включении настройки "Treat Warnings as Errors", но это не всегда возможно и порой вносит дополнительную сложность. 


## Дополнительные реккомендации
* Поддерживаем код без варнингов, в тех случаях, где избавиться от варнинга невозможно, но мы уверены, что информация о нем нам не интересна и бесполезна отключаем директивыми компилятора
``` objective-c
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"

int a;

#pragma clang diagnostic pop
```
* Перед каждым мажорным релизом в аппсторе прогонять код через дополнительные инструменты XCode (статический анализатор, Instruments)
* Для строк локализации заводим константы, в PVLocalizedString используем константную
* По-минимуму использовать глобальный импорт файлов (в особенности, которые часто меняются). Например, для локализованных строк можем использовать предобъявление через extern, в случае, если предобъявленная константа не найдена вылезет ошибка на этапе работы линкера. В .pch файл в основном добавляем объявление глобальных библиотек, используемых повсеместно по проекту.