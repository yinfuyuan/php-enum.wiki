## [English Document](https://github.com/yinfuyuan/php-enum/wiki)

# PHP 枚举

PHPEnum是为PHP开发人员准备的枚举类库。其想法来源于 [Java枚举](https://docs.oracle.com/javase/8/docs/api/java/lang/Enum.html) 并利用PHP的特性实现了单值枚举和多值枚举。PHPEnum与Laravel集成非常方便。

如果您正在使用旧版本，你可以通过下面的链接找到正确的文档

- [Version-1.3 文档](https://github.com/yinfuyuan/php-enum/wiki/Version-1.3-CN) 依赖 PHP version 5.6

- [Version-1.2 文档](https://github.com/yinfuyuan/php-enum/wiki/Version-1.2-CN) 依赖 PHP version 7.1

## 快速开始

PHPEnum用起来和Java枚举很像，比如定义一个表示性别的枚举

在Java中:

    public enum GenderEnum {
        MALE(1, "male"),
        FEMALE(2, "female");
    
        private Integer id;
        private String name;
    
        GenderEnum(Integer id, String name) {
            this.id = id;
            this.name = name;
        }
    
        public Integer getId() {
            return id;
        }
    
        public String getName() {
            return name;
        }
    }

使用PhpEnum:

    class GenderEnum extends \PhpEnum\Enum
    {
        const MALE = [1, 'male'];
        const FEMALE = [2, 'female'];
    
        private $id;
        private $name;
    
        protected function construct($id, $name)
        {
            $this->id = $id;
            $this->name->$name;
        }
    
        public function getId()
        {
            return $this->id;
        }
        
        public function getName()
        {
            return $this->name;
        }
    }

你会发现它们的用法也非常相似

在Java中:

    GenderEnum.values(); // enum instance array
    GenderEnum.valueOf("FEMALE"); // enum instance
    GenderEnum.MALE.equals(GenderEnum.valueOf("MALE")); // true
    GenderEnum.MALE.name(); // MALE
    GenderEnum.MALE.ordinal(); // 0
    GenderEnum.MALE.toString(); // MALE
    GenderEnum.MALE.getId(); // 1
    GenderEnum.MALE.getName(); // male

使用PhpEnum:

    GenderEnum::values(); // enum instance array
    GenderEnum::valueOf('FEMALE'); // enum instance
    GenderEnum::MALE()->equals(GenderEnum::valueOf('MALE')); // true
    GenderEnum::MALE()->name(); // MALE
    GenderEnum::MALE()->ordinal(); // 0
    (string)GenderEnum::MALE(); // MALE
    GenderEnum::MALE()->getId(); // 1
    GenderEnum::MALE()->getName(); // male

不仅如此，PhpEnum还在子类中提供了高级功能

    GenderEnum::MALE()->idEquals(1); // true
    GenderEnum::MALE()->NameEquals('male'); // true
    GenderEnum::containsId(1); // 1
    GenderEnum::containsName('male'); // 1
    GenderEnum::ofId(1); // enum instance
    GenderEnum::ofName('male'); // enum instance