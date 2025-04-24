graph TD
    subgraph 前端层
        UI[star-ui<br/>Vue3/Vue2/uni-app]
    end

    subgraph 网关层
        GW[star-server<br/>网关服务]
        AUTH[star-auth<br/>认证中心]
    end

    subgraph 业务模块层
        SYSTEM[star-module-system<br/>系统模块]
        DC[star-module-dc<br/>疾控模块]
        BPM[star-module-bpm<br/>工作流模块]
        PAY[star-module-pay<br/>支付模块]
        MALL[star-module-mall<br/>商城模块]
        CRM[star-module-crm<br/>CRM模块]
        REPORT[star-module-report<br/>报表模块]
        MEMBER[star-module-member<br/>会员模块]
        ERP[star-module-erp<br/>ERP模块]
    end

    subgraph 基础设施层
        FRAMEWORK[star-framework<br/>框架层]
        DEPENDENCIES[star-dependencies<br/>依赖管理]
        INFRA[star-module-infra<br/>基础设施]
    end

    subgraph 数据存储层
        DB[(MySQL<br/>数据库)]
        CACHE[(Redis<br/>缓存)]
        STORAGE[(文件存储<br/>MinIO等)]
    end

    UI --> GW
    GW --> AUTH
    AUTH --> SYSTEM
    AUTH --> DC
    AUTH --> BPM
    AUTH --> PAY
    AUTH --> MALL
    AUTH --> CRM
    AUTH --> REPORT
    AUTH --> MEMBER
    AUTH --> ERP
    
    SYSTEM --> FRAMEWORK
    DC --> FRAMEWORK
    BPM --> FRAMEWORK
    PAY --> FRAMEWORK
    MALL --> FRAMEWORK
    CRM --> FRAMEWORK
    REPORT --> FRAMEWORK
    MEMBER --> FRAMEWORK
    ERP --> FRAMEWORK
    
    FRAMEWORK --> DEPENDENCIES
    FRAMEWORK --> INFRA
    
    INFRA --> DB
    INFRA --> CACHE
    INFRA --> STORAGE

    style UI fill:#f9f,stroke:#333,stroke-width:2px
    style GW fill:#bbf,stroke:#333,stroke-width:2px
    style AUTH fill:#bbf,stroke:#333,stroke-width:2px
    style SYSTEM fill:#bfb,stroke:#333,stroke-width:2px
    style DC fill:#bfb,stroke:#333,stroke-width:2px
    style BPM fill:#bfb,stroke:#333,stroke-width:2px
    style PAY fill:#bfb,stroke:#333,stroke-width:2px
    style MALL fill:#bfb,stroke:#333,stroke-width:2px
    style CRM fill:#bfb,stroke:#333,stroke-width:2px
    style REPORT fill:#bfb,stroke:#333,stroke-width:2px
    style MEMBER fill:#bfb,stroke:#333,stroke-width:2px
    style ERP fill:#bfb,stroke:#333,stroke-width:2px
    style FRAMEWORK fill:#fbb,stroke:#333,stroke-width:2px
    style DEPENDENCIES fill:#fbb,stroke:#333,stroke-width:2px
    style INFRA fill:#fbb,stroke:#333,stroke-width:2px
    style DB fill:#ff9,stroke:#333,stroke-width:2px
    style CACHE fill:#ff9,stroke:#333,stroke-width:2px
    style STORAGE fill:#ff9,stroke:#333,stroke-width:2px