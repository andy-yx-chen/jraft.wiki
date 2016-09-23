# ptr\<T\>
There were several things drive me to idea of ptr\<T\> instead of shared_ptr\<T\>
1. lock free and delayed free memory management, which becomes a big topic and not implemented in cornerstone
2. if #1 is not implemented, reduce one memory allocation 
3. I don't like shared_ptr\<T\> and weak_ptr\<T\>, especially weak_ptr\<T\>, name is weak, I used ptr\<T\> and ptr\<T&\> instead, ptr\<T&\> could be null ref, so, you can do ptr\<T&\> pref = p; and if you want to de-ref, if(pref) ptr\<T\> p = &pref;

# Performance

I only did the perf test under Windows (msvc++ 14.0) between shared_ptr and ptr, with "-Ox", I found ptr has more than 20% better than shared_ptr with the following test code, one possible solution is make your ctor private and friend to make_share

`using namespace std;

namespace sharedptr {
    class Class2;

    class Class1 {
    public:
        Class1(int items, const shared_ptr\<Class2\>& cls2)
            : cls2_(cls2), values_(new int[items]), items_(items) {
        }

        int valueAt(int idx) const {
            if (idx \>= items_) {
                throw std::runtime_error("out of range");
            }

            return *(values_.get() + idx);
        }

        void setValue(int idx, int value) {
            if (idx \>= items_) {
                throw std::runtime_error("out of range");
            }

            *(values_.get() + idx) = value;
        }

        int items() const {
            return items_;
        }

    private:
        shared_ptr\<Class2\> cls2_;
        shared_ptr\<int\> values_;
        int items_;
    };

    class Class2 {
    public:
        Class2()
            : cls1_() {}

        int valueAt(int idx) const {
            if (!cls1_.expired()) {
                shared_ptr\<Class1\> cls1(cls1_.lock());
                return cls1-\>valueAt(idx);
            }

            return -1;
        }

        void setValueHolder(const shared_ptr\<Class1\>& cls1) {
            cls1_ = cls1;
        }

        shared_ptr\<Class1\> valueHolder() {
            return cls1_.lock();
        }
    private:
        weak_ptr\<Class1\> cls1_;
    };

    shared_ptr\<Class1\> createClass1(int values, const shared_ptr\<Class2\>& cls2) {
        return shared_ptr\<Class1\>(new Class1(values, cls2));
    }

    double average(const shared_ptr\<Class1\>& cls1) {
        int sum(0);
        for (int i = 0; i \< cls1-\>items(); ++i) {
            sum += cls1-\>valueAt(i);
        }

        return sum / (double)cls1-\>items();
    }

    double average(const shared_ptr\<Class2\>& cls2) {
        int sum(0);
        const shared_ptr\<Class1\> cls1(cls2-\>valueHolder());
        for (int i = 0; i \< cls1-\>items(); ++i) {
            sum += cls1-\>valueAt(i);
        }

        return sum / (double)cls1-\>items();
    }

    void bg_thread() {
        for (int i = 0; i \< 500000; ++i)
        {
            shared_ptr\<Class2\> cls2(new Class2());
            shared_ptr\<Class1\> cls1(createClass1(100, cls2));
            cls2-\>setValueHolder(cls1);
            for (int i = 0; i \< cls1-\>items(); i++) {
                cls1-\>setValue(i, i + 10);
            }

            average(cls1);
            average(cls2);
        }
    }

    void test_shared_ptr() {
        std::thread t1(bg_thread);
        for (int i = 0; i \< 100000; ++i) {
            shared_ptr\<Class2\> cls2(new Class2());
            shared_ptr\<Class1\> cls1(createClass1(100, cls2));
            cls2-\>setValueHolder(cls1);
            for (int i = 0; i \< cls1-\>items(); i++) {
                cls1-\>setValue(i, i + 10);
            }

            average(cls1);
            average(cls2);
        }

        t1.join();
    }
}

namespace ptr_t {
    using namespace cornerstone;
    class Class2;

    class Class1 {
    public:
        Class1(int items, const ptr\<Class2\>& cls2)
            : cls2_(cls2), values_(cs_alloc\<int\>(items * sizeof(int))), items_(items) {
        }

        int valueAt(int idx) const {
            if (idx \>= items_) {
                throw std::runtime_error("out of range");
            }

            return *(values_.get() + idx);
        }

        void setValue(int idx, int value) {
            if (idx \>= items_) {
                throw std::runtime_error("out of range");
            }

            *(values_.get() + idx) = value;
        }

        int items() const {
            return items_;
        }

    private:
        ptr\<Class2\> cls2_;
        ptr\<int\> values_;
        int items_;
    };

    class Class2 {
    public:
        Class2()
            : cls1_() {}

        int valueAt(int idx) const{
            if (cls1_) {
                return (*cls1_).valueAt(idx);
            }

            return -1;
        }

        void setValueHolder(const ptr\<Class1\>& cls1) {
            cls1_ = cls1;
        }

        ptr\<Class1\> valueHolder() {
            return &cls1_;
        }
    private:
        ptr\<Class1&\> cls1_;
    };

    ptr\<Class1\> createClass1(int values, const ptr\<Class2\>& cls2) {
        return cs_new\<Class1\>(values, cls2);
    }

    double average(const ptr\<Class1\>& cls1) {
        int sum(0);
        for (int i = 0; i \< cls1-\>items(); ++i) {
            sum += cls1-\>valueAt(i);
        }

        return sum / (double)cls1-\>items();
    }

    double average(const ptr\<Class2\>& cls2) {
        int sum(0);
        const ptr\<Class1\> cls1(cls2-\>valueHolder());
        for (int i = 0; i \< cls1-\>items(); ++i) {
            sum += cls1-\>valueAt(i);
        }

        return sum / (double)cls1-\>items();
    }

    void bg_thread() {
        for (int i = 0; i \< 500000; ++i)
        {
            ptr\<Class2\> cls2(cs_new\<Class2\>());
            ptr\<Class1\> cls1(createClass1(100, cls2));
            cls2-\>setValueHolder(cls1);
            for (int i = 0; i \< cls1-\>items(); i++) {
                cls1-\>setValue(i, i + 10);
            }

            average(cls1);
            average(cls2);
        }
    }

    void test_ptr() {
        thread t1(bg_thread);
        for (int i = 0; i \< 100000; ++i) {
            ptr\<Class2\> cls2(cs_new\<Class2\>());
            ptr\<Class1\> cls1(createClass1(100, cls2));
            cls2-\>setValueHolder(cls1);
            for (int i = 0; i \< cls1-\>items(); i++) {
                cls1-\>setValue(i, i + 10);
            }

            average(cls1);
            average(cls2);
        }

        t1.join();
    }
}
void perf_test() {


    auto t1 = std::chrono::high_resolution_clock::now();
    sharedptr::test_shared_ptr();

    auto t2 = std::chrono::high_resolution_clock::now();

    // fractional duration: no duration_cast needed
    std::chrono::duration\<double, std::milli\> fp_ms = t2 - t1;

    cout \<\< "shared_ptr took " \<\< fp_ms.count() \<\< " ms" \<\< endl;

    auto t11 = std::chrono::high_resolution_clock::now();
    ptr_t::test_ptr();

    auto t21 = std::chrono::high_resolution_clock::now();

    // fractional duration: no duration_cast needed
    std::chrono::duration\<double, std::milli\> fp_ms1 = t21 - t11;

    cout \<\< "ptr took " \<\< fp_ms1.count() \<\< " ms" \<\< endl;

}`
