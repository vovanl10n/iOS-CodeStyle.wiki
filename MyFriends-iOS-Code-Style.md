
### Любой проект начинаем с добавления в репозиторий .gitignore
https://github.com/github/gitignore/blob/master/Objective-C.gitignore


### Общие рекомендации по именованию свойств/методов/тп от Apple
https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html


### Работа с графическими ресурсами
Используем .assets  
Предпочтение отдаем pdf  
Придерживаемся правил именования, описанных по ссылке: https://github.com/dkhamsing/ios-asset-names


### Nullability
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


### Dot-Notation Syntax
Dot-Notation должен быть использован **всегда** для доступа и изменения свойств. В остальных случаях используем Bracket-Notation.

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

