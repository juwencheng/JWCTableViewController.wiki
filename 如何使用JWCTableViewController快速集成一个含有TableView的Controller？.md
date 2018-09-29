## JWCTableViewController 的定义

```
@interface JWCTableViewController : UIViewController

+ (instancetype)tableViewControllerWithStyle:(UITableViewStyle)style;

- (void)configureTableView;

- (void)addTableViewConstraints;

@property(nonatomic, strong, readonly) UITableView *tableView;


@end

- (void)viewDidLoad {
    [super viewDidLoad];
    [self jwc_setupSubViews];
}

- (void)jwc_setupSubViews {
    self.view.backgroundColor = self.tableView.backgroundColor;
    [self.view addSubview:self.tableView];
    [self addTableViewConstraints];
    [self configureTableView];
}
```
通过定义了解了方法的执行过程，执行顺序如下：`jwc_setupSubViews -> addTableViewConstraints -> configureTableView`
其中 `addTableViewConstraints ` 和 `configureTableView` 是可以被子类继承的。如果想要修改 `tableView`的布局或者设置样式，可以在这两个方法添加相关代码。

## 示例

### Controller

新建一个继承自 `JWCTableViewController` 的类，名为 `SettingVC`，其实现如下
```
- (void)viewDidLoad {
    [super viewDidLoad];
    self.title = @"推送";
    [self registerReuseCells];
    [self setupData];
}

- (void)setupData {
    JWCSettingCellItem *item1 = [[JWCSettingCellItem alloc] init];
    item1.title = @"菜单1";
    item1.style = JWCSettingCellItemStyleArraw;
    item1.operation = ^(NSIndexPath *indexPath) {
        NSLog(@"点击 菜单1");
    };
    
    JWCSettingCellItem *item2 = [[JWCSettingCellItem alloc] init];
    item2.title = @"菜单2";
    item2.style = JWCSettingCellItemStyleNone;
    
    JWCSettingCellItem *item3 = [[JWCSettingCellItem alloc] init];
    item3.title = @"菜单3";
    item3.style = JWCSettingCellItemStyleSwitch;
    
    JWCTableViewSectionData *group = [[JWCTableViewSectionData alloc] init];
    group.children = @[item1, item2, item3];
    // 设置 cell 的高度，可以是固定值，也可以是 UITableViewAutomaticDimension
    group.rowHeight = 50;
    
    [self.tableView reloadData:@[group]];
    
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t) (2 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
        JWCSettingCellItem *item4 = [[JWCSettingCellItem alloc] init];
        item4.title = @"菜单4";
        item4.style = JWCSettingCellItemStyleSwitch;
        [self.tableView appendData:@[item4] toSection:0];
        
        dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t) (2 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
            [self.tableView removeData:@[item4] fromSection:0];
        });
    });
}

- (void)registerReuseCells {
    [self.tableView registerReuseCellClass:[JWCSettingCell class] withCellDataClass:[JWCSettingCellItem class]];
}
```

`JWCTableViewSectionData` 是库中默认实现的类；`JWCSettingCellItem` 是继承自 `JWCTableViewCellData` 的数据类；`JWCSettingCell` 是继承自 `UITableViewCell` 且实现了 `<JWCTableViewCellDataProtocol>` 协议的类；

***

*注意：实现 JWCTableViewCellDataProtocol 协议后，必须实现 rowHeight 和 operation 两个方法，可以手动增加 @synthesize 快速实现*

***

### JWCSettingCell

```
@interface JWCSettingCell : UITableViewCell<JWCTableViewCellDataProtocol>

@end

@implementation JWCSettingCell {
    UISwitch *_switch;
    CGFloat _rowHeight;
    JWCTableViewCellTapOperation _operation;
}
@synthesize rowHeight = _rowHeight;
@synthesize operation = _operation;

- (void)configureData:(JWCTableViewCellData *)cellData {
    JWCSettingCellItem *data = (JWCSettingCellItem *) cellData;
    [super configureData:data];
    if (data.icon) {
        self.imageView.image = [UIImage imageNamed:data.icon];
    }
    self.textLabel.text = data.title;
    if (data.style == JWCSettingCellItemStyleArraw) {
        self.accessoryType = UITableViewCellAccessoryDisclosureIndicator;
    } else if (data.style == JWCSettingCellItemStyleNone) {
        self.accessoryType = UITableViewCellAccessoryNone;
    } else if (data.style == JWCSettingCellItemStyleSwitch) {
        if (!_switch) {
            _switch = [[UISwitch alloc] init];
        }
        self.accessoryView = _switch;
    }
}

@end
```

### JWCSettingCellItem

```
typedef enum : NSUInteger {
    JWCSettingCellItemStyleNone,
    JWCSettingCellItemStyleArraw,
    JWCSettingCellItemStyleSwitch,
} JWCSettingCellItemStyle;

@interface JWCSettingCellItem : JWCTableViewCellData

@property(nonatomic, copy) NSString *title;
@property(nonatomic, copy) NSString *icon;
@property(nonatomic, assign) Class willShowClass;
@property(nonatomic, assign) JWCSettingCellItemStyle style;


@end

@implementation JWCSettingCellItem



@end
```

至此，可以执行程序看看效果吧！